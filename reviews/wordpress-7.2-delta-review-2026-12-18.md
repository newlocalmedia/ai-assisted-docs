# WordPress 7.2 Security Delta Review — 2026-12-18

Scope: changes between WordPress 7.1 and 7.2 that affect the four canonical security documents. Sources are the 7.2 release post, the [7.2 Field Guide](https://make.wordpress.org/core/2026/11/20/wordpress-7-2-field-guide/), and the dev notes cited in each item below, all fetched on 2026-12-18. I listed the titles on all three pages of the [`dev-notes+7-2` tag](https://make.wordpress.org/core/tag/dev-notes+7-2/) and read the security-relevant ones; editor, design-tool, accessibility, and jQuery notes were not read. The tag includes one note the Field Guide does not link (the Secrets API, item 8). Code claims come from reading WordPress 7.2 core, compared with 7.1, 7.1.3, and 7.1.5 where noted. This review follows the [7.1 delta review](wordpress-7.1-delta-review-2026-10-07.md).

Each claim carries one of four labels: **Dev note** (taken from a published note and not checked in code), **Code read** (checked in 7.2 source), **Run** (observed on a local WordPress 7.2 site; see “Lab pass”), or **Open question**. MCP Adapter and WP-CLI behaviour was last tested on 7.1.3 with MCP Adapter 0.7.0, and is not re-checked here.

Policy: the documents are updated for major releases only (the human editor, 2026-12-18). The 7.1.4 and 7.1.5 security releases are listed below for the record, and no document changes are proposed for them.

## Current releases

| Release | Date | Type |
|---|---|---|
| 7.1.3 | 2026-10-06 | Maintenance and security (covered by the 7.1 review) |
| 7.1.4 | 2026-10-28 | Security |
| 7.1.5 | 2026-11-18 | Security |
| 7.2 “Vince” | 2026-12-08 | Major — **current** |

The WordPress.org version API marks 7.1 through 7.1.4 as insecure and 7.1.5 as outdated. The 7.2 release post announces PHP 8.6 support and a new default theme, Ipsum (`WP_DEFAULT_THEME` is `ipsum` in 7.2; **Code read**). The [PHP 8.6 dev note](https://make.wordpress.org/core/2026/11/23/wordpress-and-php-8-6/) says 7.2 is fully compatible with PHP 8.6, leaves the minimum supported version at PHP 7.4, and points out that the “beta support” label for new PHP versions has been retired.

The [requirements page](https://wordpress.org/about/requirements/) now recommends PHP 8.3 or greater and MariaDB 10.11 or greater or **MySQL 8.4** or greater. The 7.1 review recorded MySQL 8.0 on 2026-10-07. This is a change to the page, not something 7.2 announced.

Sources: [7.2 release post](https://wordpress.org/news/2026/12/vince/), [7.1.4](https://wordpress.org/news/2026/10/wordpress-7-1-4/), [7.1.5](https://wordpress.org/news/2026/11/wordpress-7-1-5-release/), [7.2 schedule](https://make.wordpress.org/core/7-2/), [requirements](https://wordpress.org/about/requirements/).

## Security-relevant changes in 7.2

### 1. Abilities API: three new core abilities

[Dev note](https://make.wordpress.org/core/2026/11/24/core-abilities-for-content-users-and-settings-in-wordpress-7-2/). **Code read** (`wp-includes/abilities.php`, `wp-includes/abilities/class-wp-abilities-content.php`, `class-wp-abilities-users.php`, and `class-wp-abilities-settings.php`).

A stock 7.2 install registers six core abilities. All six set `meta.public` to `true` and no `show_in_rest`. `WP_Ability` resolves `show_in_rest` from `public` when it is not set (`class-wp-ability.php`, line 413), so all six are REST-exposed. The 7.1 review found that MCP Adapter 0.7.0 exposes an ability when `meta.mcp.public` is set to true or, failing that, when `public` is; by that rule all six are also MCP-exposed. That has not been re-tested on 7.2.

| Ability | Who can run it | Notes |
|---|---|---|
| `core/get-site-info` | `manage_options` | Now declared with `required_capabilities`. 7.1.5 used a `permission_callback` checking the same capability |
| `core/get-environment-info` | `view_site_health_checks` | **Changed.** 7.1.5 required `manage_options`. Core grants `view_site_health_checks` to users who have `install_plugins`, and on Multisite only to Super Admins |
| `core/get-user-info` | Any logged-in user, own account only | Unchanged |
| `core/settings-get` | `manage_options` | New. Registered only when at least one setting is exposed. Core exposes 19 of its own settings by default on a single site, including `siteurl` and `admin_email` (17 on Multisite, where those two are not registered). Plugin settings need `show_in_abilities` |
| `core/users-query` | Any logged-in user | New. See below |
| `core/content-query` | Any logged-in user | New. See below |

`core/users-query`: the permission callback requires a logged-in user. Filtering by `roles` or `usernames` also requires `list_users`. For a caller without `list_users`, the query is limited to authors with published posts in publicly viewable post types. The `/wp/v2/users` controller applies the same kind of limit to post types with `show_in_rest`, so the two lists can differ. By default it returns `id`, `name`, `link`, `slug`, and, when avatars are enabled, `avatar_urls`. `description` and `url` can be requested for any listed user. `username`, `email`, `first_name`, `last_name`, `nickname`, `locale`, `registered`, and `roles` are returned only for the caller’s own account or for users the caller can edit (`edit_user`).

`core/content-query`: the permission callback requires a logged-in user and a post type exposed to abilities. Any logged-in user may query `publish`, `private`, and other publicly viewable statuses. Any other explicitly requested status, such as `draft`, requires the post type’s `edit_posts`. Each row must also pass the ability’s own per-post read check. The query uses `perm => readable` unless the caller has the post type’s `read_private_posts`. Raw fields are returned only for posts the caller can edit, and password-protected content is unlocked only for users who can edit that post. Only posts and pages are exposed by default (`wp-includes/post.php`). Custom post types and plugin settings need the new `show_in_abilities` argument, which defaults to `false` and is not inherited from `public` or `show_in_rest`. The dev note says not to set it on settings that hold secrets such as API keys.

The default theme and the bundled Akismet plugin also register abilities. Ipsum, when active, registers `ipsum/get-design-guide` with `public => true` and `required_capabilities` of `edit_theme_options`, and no `permission_callback`. Akismet, when active and set up with an API key, registers two abilities with `show_in_rest => true` and a `permission_callback` that requires `moderate_comments`. It sets `meta.mcp.public` to `true` only when its `akismet_enable_mcp_access` option is `'1'`. Without an API key it registers none (**Run**).

**Document impact:**

- Benchmark 11.4’s Default Value says “The three core abilities are REST-exposed” and lists three. That is now wrong.
- Benchmark 5.4 (unauthenticated user enumeration) is not affected, because the new ability requires a logged-in user.
- Benchmark 5.9 already covers what the ability publishes (`slug`, `link`, and `name` for public authors), so it needs no change. Its rationale could name the ability among the places those values appear.
- Benchmark 5.6 is affected. Its example removes the `/wp/v2/users` routes for everyone without `list_users`, but on 7.2 any logged-in user can still list public authors and their public profile fields through `core/users-query`.

Separately, and not caused by 7.2: Benchmark 5.6’s example does what 5.4 tells readers not to do (“Do not unset the users routes for every user without `list_users`”). This needs a decision whichever way the 7.2 items go.

### 2. Abilities API: `required_capabilities` and input preparation

[Dev note](https://make.wordpress.org/core/2026/11/19/abilities-api-updates-in-wordpress-7-2/). Labelled per item.

- **Code read** (`class-wp-ability.php`): the new `required_capabilities` registration argument. `check_permissions()` checks each capability with `current_user_can()` and then runs `permission_callback` if there is one. `permission_callback` may be omitted when `required_capabilities` is non-empty. When both are missing, the `WP_Ability` constructor throws, and the registry catches the exception and returns `null`.
- **Code read:** `wp_ability_permission_result` still runs on the final result and can still turn a denial into an allow, including a denial caused by a missing required capability.
- **Code read:** the order inside `WP_Ability::execute()` is unchanged from 7.1.3, except that `prepare_input()` (normalize, validate, and sanitize) replaces the separate normalize and validate steps. The order is `wp_ability_invoked`, `wp_pre_execute_ability`, `prepare_input()`, `check_permissions()`, `wp_before_execute_ability`, and then execution. `wp_pre_execute_ability` still returns before preparation and the permission check.
- **Code read** (`class-wp-rest-abilities-v1-run-controller.php`): the REST run endpoint’s permission callback still prepares input and calls `check_permissions()` before `execute()`. The 7.1 finding stands: `wp_pre_execute_ability` does not bypass the permission check over REST.
- **Dev note:** sanitization failures now stop execution with `ability_invalid_input` (HTTP 400), where 7.1 could fall back to the unsanitized input. Code that calls `check_permissions()` directly must call `prepare_input()` first and stop on an error. **Code read:** the REST controller’s `sanitize_input_for_ability()` is deprecated and returns its input unchanged.
- **Code read** (`class-wp-rest-abilities-v1-list-controller.php`): the REST list and get routes still require `current_user_can( 'read' )`. The new `has_required_capabilities=true` filter hides abilities whose declared capabilities the caller lacks. It runs no permission callback, so it helps with discovery and is not an access control.

**Document impact:** Benchmark 11.4’s audit step asks reviewers to confirm that each exposed ability “supplies a `permission_callback`.” In 7.2, an ability with only `required_capabilities` is valid. Three of the six core abilities (`core/get-site-info`, `core/get-environment-info`, and `core/settings-get`), as well as Ipsum’s, have no `permission_callback`. Read literally, the step now flags them.

### 3. Client-side media processing and cross-origin isolation on more screens

[Dev note](https://make.wordpress.org/core/2026/11/17/media-changes-in-wordpress-7-2/). **Dev note.**

Client-side processing, and the `Document-Isolation-Policy: isolate-and-credentialless` header it depends on, now also run on the Media Library (grid mode) and the Add New Media File screen, as well as the block editor. The media modal on isolated screens uses the same pipeline. Isolation also blocks same-origin access to iframes that are not isolated. On Multisite networks with an upload space limit, each browser-generated sub-size now counts against the quota, so an upload near the limit can succeed with some sizes missing and no notice to the user. The editor page is no longer output-buffered and rewritten to add `crossorigin="anonymous"`. `wp_start_cross_origin_isolation_output_buffer()` and `wp_add_crossorigin_attributes()` are deprecated.

**Document impact:** the Benchmark §1.2 CSP note and the Runbook CSP comment name only the block editor. A CSP without `worker-src 'self' blob:` now also triggers the server-side fallback on the two media screens and in the media modal on isolated screens. The fallback is still safe.

### 4. `WP_DEBUG` defaults to `true` for the `local` environment type

[Dev note](https://make.wordpress.org/core/2026/11/19/miscellaneous-developer-changes-in-wordpress-7-2/). **Code read** (`default-constants.php`, 7.1.5 and 7.2).

When `WP_DEBUG` is not defined and `WP_ENVIRONMENT_TYPE` is `local`, 7.2 sets `WP_DEBUG` to `true`. 7.1.5 already did this for `development` and when `WP_DEVELOPMENT_MODE` is set. `WP_DEBUG_DISPLAY` still defaults to `true`, so such a site displays PHP notices and warnings. A value defined in `wp-config.php` still wins.

**Document impact:** Benchmark 4.3 already requires `WP_DEBUG` and `WP_DEBUG_DISPLAY` to be defined as `false`, which covers this. The audit step does not check the environment type. A production site that leaves both constants undefined and carries `local` over from a developer’s configuration displays errors from 7.2 on. The same was already true of `development`.

### 5. Automatic updates skip sites running from a Git worktree or submodule

[Dev note](https://make.wordpress.org/core/2026/11/19/miscellaneous-developer-changes-in-wordpress-7-2/). **Code read** (`class-wp-automatic-updater.php`).

`WP_Automatic_Updater::is_vcs_checkout()` has long disabled automatic updates when it finds a `.svn`, `.git`, `.hg`, or `.bzr` directory in or above the WordPress root. 7.2 replaces `is_dir()` with `file_exists()`, so a *file* with one of those names also counts. Git worktrees and submodules use a `.git` file, so sites deployed from a Git worktree or submodule stop receiving automatic core, plugin, theme, and translation updates. Site Health reports the reason. The `automatic_updates_is_vcs_checkout` filter still decides.

**Document impact:** Benchmark 4.5 (automatic core updates) audits only `WP_AUTO_UPDATE_CORE` and `AUTOMATIC_UPDATER_DISABLED`. That gap is older than 7.2, since a `.git` directory already switched updates off, but 7.2 widens it to worktree and submodule deployments.

### 6. Application password creation now emails the user

[Dev note](https://make.wordpress.org/core/2026/11/19/miscellaneous-developer-changes-in-wordpress-7-2/). **Dev note.**

7.2 emails the account owner when a named application password is created, if the account has a valid email address. This covers every path: the profile screen, the Authorize Application screen, the REST API, or a direct method call. It can be turned off with `wp_send_application_password_created_email`. The email names the password and does not include its value.

**Document impact:** none required. It complements Benchmark 5.5, which lists application password creation among the actions that need reauthentication “to prevent persistent backdoors”: a user who did not create the password now normally gets an email. Separately, the creation and update hooks now receive unslashed data, so callbacks that call `wp_unslash()` themselves should stop.

### 7. Smaller changes checked

**Dev note** unless labelled. Only the `/random/` redirect needs a document change.

- **`NO_BACKSLASH_ESCAPES`** ([dev note](https://make.wordpress.org/core/2026/10/09/no_backslash_escapes-sql-mode-is-now-turned-off-by-default-in-wordpress-7-2/)): turned off for the WordPress database session, because WordPress escapes with backslashes. The documents do not mention SQL modes.
- **`rest_allowed_cors_methods`** ([dev note](https://make.wordpress.org/core/2026/11/17/rest-api-changes-in-wordpress-7-2/)): a new filter for `Access-Control-Allow-Methods`, which was a fixed list before. It can narrow the methods advertised for a namespace. It is optional hardening, and the default list is unchanged. A valid methods header that a response sets itself is no longer overwritten by the default.
- **Comment status** (same note): the comments endpoint’s `status` parameter is now always an array. Core’s permission check is unchanged, but custom access checks that compare `$request['status']` to a string no longer match.
- **Revision meta** (same note): revision and autosave REST responses include only meta registered for revisions.
- **`data-wp-html` and `asDangerousHTML()`** ([dev note](https://make.wordpress.org/core/2026/11/17/changes-to-the-interactivity-api-in-wordpress-7-2/)): a new Interactivity API directive that renders unsanitized HTML from explicitly marked values. This is developer guidance, which the documents do not cover.
- **`/random/` redirect** ([dev note](https://make.wordpress.org/core/2026/11/05/your-content-is-going-to-get-more-random/)): redirects to a random published post, including by author slug at `/random/author/<slug>/`. **Run:** the route returns 302 for an author with a published post and 404 for an unknown slug, so it confirms which author slugs exist. A web-server rule that blocks only `/author/` does not match it. A plugin that blocks author archives inside WordPress can cover it (see “Lab pass”). It can be disabled with `wp_enable_random_content_redirect`.
- **Script concatenation retired** ([misc. note](https://make.wordpress.org/core/2026/11/19/miscellaneous-developer-changes-in-wordpress-7-2/)): `COMPRESS_SCRIPTS`, `COMPRESS_CSS`, and `ENFORCE_GZIP` are no longer read. The documents do not mention them.

The Field Guide lists no changes to password hashing, sessions and cookies, nonces, KSES, XML-RPC, or file-editing constants.

### 8. The Secrets API was announced for 7.2 and then removed

[Dev note](https://make.wordpress.org/core/2026/11/11/the-secrets-api-in-wordpress-7-2/). **Dev note** and **Code read.**

The 2026-11-11 dev note describes an encrypted credential store keyed by a new `WP_SECRETS_KEY` constant. A 2026-11-17 update at the top of the note says it “will no longer be shipping with WordPress 7.2” ([r65538](https://core.trac.wordpress.org/changeset/65538)). A search of all 7.2 core files finds neither `wp_set_secret` nor `WP_SECRETS_KEY`.

**Document impact:** none. The note is still tagged `dev-notes-7-2`, so the documents should not cite it as a 7.2 feature. If the API ships in a later release, it bears on the Benchmark’s secrets and key-management controls and on the Style Guide glossary.

## Items left open by the 7.1 review

**`/wp/v2/media/{id}/sideload` capability — settled. Code read (7.2).** `sideload_item_permissions_check()` calls `edit_media_item_permissions_check()`, which requires `upload_files` and then the posts controller’s update check: `edit_post` on the attachment. The target attachment must be an image or a PDF, and 7.2 refuses attachments stored outside the uploads directory. The uploaded file goes through `wp_handle_upload()` or `wp_handle_sideload()`. Raster sub-sizes must have readable dimensions. Two companion files are exempt from the dimension check: the `animated_video` companion of an animated GIF (a video), and a kept source-format original such as a HEIC file.

**AVIF “MIME-type check is bypassed” — settled. Code read (7.2).** The 7.1 dev note says the check “is bypassed for client-decoded uploads” and points to a security FAQ that the note does not contain. In code, the check bypassed is `wp_prevent_unsupported_mime_type_uploads`, which refuses an image type the server’s image editor cannot process. `create_item_permissions_check()` skips it when client-side processing is enabled and the request sets `generate_sub_sizes` to `false`. The file still goes through `wp_handle_upload()` with only `test_form` overridden, so `upload_mimes` and the file type and extension checks still apply. Core’s only `upload_mimes` callbacks are the Multisite `upload_filetypes` check and the font controller’s font types, and none is added to `wp_prevent_unsupported_mime_type_uploads` or `wp_check_filetype_and_ext`. This is not a bypass of the allowed-types list.

The 7.2 media note describes a separate Multisite change. A sideloaded sub-size in the attachment’s output format is exempt from the network’s `upload_filetypes` setting for the duration of the sideload, which matches the classic path. Other formats remain subject to the network’s list, and `upload_mimes` restrictions still apply. This is in the **Dev note** and was seen in `sideload_item()` (**Code read**).

## Missed by the 7.1 review

**`POST /wp/v2/media` fetches a remote URL on the server. Code read.** The `url` argument exists in 7.1, 7.1.3, 7.1.5, and 7.2. The media create endpoint accepts it and downloads that image server-side. It exists for cross-origin-isolated editor screens, where the browser cannot fetch the image itself.

- **Permission:** it requires `upload_files` (Author and above by default), plus `edit_post` on any parent post.
- **Validation:** the argument is checked with `wp_http_validate_url()`.
- **Download (7.1.5 and 7.2):** the URL’s file extension must map to an allowed `image/` type before anything is downloaded. The download goes through `download_url()`, which calls `wp_safe_remote_get()`, and is capped at `wp_max_upload_size()` when that is above zero. The 7.1.0 code path was not read for these details.

The [7.1 media dev note](https://make.wordpress.org/core/2026/07/22/client-side-media-processing-in-wordpress-7-1/) mentions the `url` parameter in one bullet. It says nothing about who may use it or how the URL is checked.

**Document impact:** none of the documents mention a server-side fetch an Author can trigger. Core’s safe-request checks are the existing protection. `WP_HTTP_BLOCK_EXTERNAL` with `WP_ACCESSIBLE_HOSTS` also applies, because the download goes through the HTTP API, which calls `WP_Http::block_request()` (**Code read**). This is a proposal for the human editor, not a defect in the documents.

## Proposed changes for approval

**Disposition (2026-12-20):** the human editor approved all 27 rows, then the three follow-ups below, and all are **applied** and merged in the document repositories. Row 2 was answered yes, so row 16 follows it, and the Benchmark README’s requirements table was updated to match. Row 7 was settled by replacing 5.6’s example with a pointer to the plugin in 5.4. Line numbers below refer to the documents before these edits. The PDF, DOCX, and EPUB files were regenerated from the merged documents the same day. This round is closed.

**Added after the post-implementation check, approved and applied 2026-12-20:**

- **28, Benchmark 5.4 Remediation.** Row 27 offers a web-server rule for `/random/author/` as one fix, but `/?author_name=<slug>&random` confirms an author slug in the same way and a path rule does not match it. Replace the sentence row 27 added with: “On WordPress 7.2 and later, also turn off random-post redirects with `add_filter( 'wp_enable_random_content_redirect', '__return_false' );` and flush rewrite rules. A web-server rule for `/author/` matches neither `/random/author/<slug>/` nor `/?author_name=<slug>&random`.”
- **29, Benchmark MySQL log reference.** Point the Log Destinations link at the 8.4 manual (`https://dev.mysql.com/doc/refman/8.4/en/log-destinations.html`), to match row 2.
- **30, Benchmark README, PHP row.** “8.4 after staging validation” → “Newer versions after staging validation”, to match row 3.

Nothing below has been applied. Each row gives the location and the smallest wording that fixes the problem. Rows 1–17 come from this review. Rows 18–26, and the changes marked “Audit” inside rows 5, 7, 9, 14, 16, and 17, come from the scoped cross-document audit run under the SOP’s Default mode on 2026-12-18. Row 27 and several corrections to this review and its rows come from a Codex fact-check on 2026-12-20, each checked against the source before it was applied. Line numbers are for the documents’ current `main`.

| # | Document | Location | Proposed change | Basis |
|---|---|---|---|---|
| 1 | Benchmark | Target Technology, first bullet (line 18) | “As of October 7, 2026 that is WordPress 7.1.3 (7.1 was released on August 19, 2026).” → “As of December 18, 2026 that is WordPress 7.2 (released December 8, 2026).” Replace “reviewed for changes in 7.1. WordPress 7.2 is scheduled for December 8, 2026 and is not covered.” with “reviewed for changes in 7.1 and 7.2.” Leave the support-policy sentence as is | Release table |
| 2 | Benchmark | Target Technology, database bullet | **Question:** should this track WordPress.org’s recommendation? It says “MySQL 8.0+ or MariaDB 10.6+”, and the page now says MySQL 8.4 and MariaDB 10.11. MariaDB 10.6 was already below the page after the 7.1 round. If yes: “MySQL 8.4+ or MariaDB 10.11+” | Requirements page |
| 3 | Benchmark | Target Technology, PHP bullet (line 24) | “(validate PHP 8.4 in staging before production rollout)” → “(validate newer PHP versions in staging before production rollout; WordPress 7.2 is compatible with PHP 8.6)” | PHP 8.6 dev note |
| 4 | Benchmark | §1.2 CSP note (line 150) | “the block editor processes images in the browser” → “the block editor (and from 7.2 the Media Library grid, the Add New Media File screen, and the media modal on those screens) processes images in the browser” | Item 3 |
| 5 | Benchmark | 4.3 Audit, after line 847 | Add: “If `WP_DEBUG` is not defined, that is a finding: WordPress turns it on when `wp_get_environment_type()` is `development`, or from WordPress 7.2 `local`, and when `WP_DEVELOPMENT_MODE` is set. Check with `wp eval 'echo wp_get_environment_type();'`.” | Item 4; audit |
| 6 | Benchmark | 4.5 Audit, after line 950 | Add: “A `.svn`, `.git`, `.hg`, or `.bzr` directory in or above the WordPress root also disables automatic updates. From WordPress 7.2, so does a file with one of those names, as in a Git worktree or submodule. Verify that this prints `bool(false)`: `wp eval 'require_once ABSPATH . "wp-admin/includes/class-wp-upgrader.php"; var_dump( ( new WP_Automatic_Updater() )->is_vcs_checkout( ABSPATH ) );'`.” | Item 5; command run on the lab site |
| 7 | Benchmark | 5.6 Remediation, after the example (line 1383) | Add: “On WordPress 7.2 and later, any logged-in user can also list public authors through the `core/users-query` ability (`/wp-json/wp-abilities/v1/abilities/core/users-query/run`). Restricting `/wp/v2/users` does not restrict it.” Settle the 5.4/5.6 conflict noted under item 1 first: if 5.6 adopts 5.4’s pattern, end instead with “`core/users-query` is not affected by it.” (Audit: `/wp-json` prefix, as in 11.4) | Item 1; lab pass |
| 8 | Benchmark | 11.4 Rationale | Add after the lifecycle-filter sentences: “WordPress 7.2 added `required_capabilities`, which are checked before `permission_callback`; an ability may declare either or both. `wp_ability_permission_result` can override a denial from either.” | Item 2 |
| 9 | Benchmark | 11.4 Audit, step 2 (line 2328) | “supplies a `permission_callback` that checks a capability” → “declares `required_capabilities`, supplies a `permission_callback`, or both, and that they check a capability”. In the step’s last sentence, after “non-sensitive data” add “or enforces appropriate access checks on the objects and fields it returns, as `core/users-query` and `core/content-query` do” | Item 2; audit |
| 10 | Benchmark | 11.4 Default Value (line 2336) | Replace the sentence beginning “The three core abilities are REST-exposed” with: “WordPress 7.2 registers six REST-exposed core abilities. `core/get-site-info` and `core/settings-get` require `manage_options`, and `core/get-environment-info` requires `view_site_health_checks`. Any logged-in user can run `core/get-user-info` for their own account, and `core/users-query` and `core/content-query`, which limit what they return to what that user may see. When active, the default theme, Ipsum, adds `ipsum/get-design-guide` (`edit_theme_options`). When active and set up with an API key, the bundled Akismet plugin adds two abilities that require `moderate_comments`.” | Item 1 |
| 11 | Benchmark | 11.4 verification line and References | After the existing line, add “Reviewed against WordPress 7.2 core code on December 18, 2026.” Add the two 7.2 Abilities API dev notes | Items 1–2 |
| 12 | Hardening Guide | Scope statement (line 15) | “through WordPress 7.1, released on August 19, 2026 (current release as of October 7, 2026: 7.1.3). WordPress 7.2 is scheduled for December 8, 2026 and is not covered.” → “through WordPress 7.2, released on December 8, 2026.” | Release table |
| 13 | Hardening Guide | §6.3 first bullet | Same change as row 3 | PHP 8.6 dev note |
| 14 | Hardening Guide | §14.3 “Abilities API Boundaries” bullet (line 559) | Add: “WordPress 7.2 adds three read-only core abilities. `core/content-query` and `core/users-query` are exposed to every logged-in user and apply per-object checks, and abilities may now declare `required_capabilities` in place of, or along with, a permission callback.” Add the 7.2 code read to the verification sentence. Audit: “authorization must live in each ability’s `permission_callback`” → “authorization must live in each ability’s `permission_callback` or, from WordPress 7.2, its `required_capabilities`” | Items 1–2 |
| 15 | Runbook | Version placeholder (line 126) and CSP comment (line 630) | “e.g. WordPress 7.1” → “e.g. WordPress 7.2”. “client-side media processing in the editor needs” → “client-side media processing in the editor (7.2+: also the Media Library and Add New Media File screens) needs” | Item 3 |
| 16 | Runbook | Database placeholders (lines 132 and 201) | Both follow the answer to row 2. Leave the changelog example at line 3434 | Requirements page |
| 17 | Style Guide | Abilities API glossary entry (line 393) | “and only the ability’s `permission_callback` controls authorization” → “while authorization comes from the ability’s `permission_callback` and, from 7.2, its `required_capabilities`, subject to those filters”. Add: “WordPress 7.2 added `required_capabilities`, a registration argument listing capabilities the caller must hold, checked before any `permission_callback`, and three read-only core abilities for content, users, and settings.” (Audit: the old sentence would contradict the new one, and the term is used in three documents) | Items 1–2 |
| 18 | Benchmark | 11.4 Description (line 2303) | “in its own `permission_callback`” → “through its own `required_capabilities`, `permission_callback`, or both” | Audit; item 2 |
| 19 | Benchmark | 11.4 Remediation (line 2334) | “Add or tighten the `permission_callback` on each exposed ability” → “Add or tighten `required_capabilities`, the `permission_callback`, or both on each exposed ability” | Audit; item 2 |
| 20 | Benchmark | 11.4 Rationale (line 2305) | “In WordPress 7.1.3, the REST list endpoints” → “In WordPress 7.1.3 and 7.2, the REST list endpoints”, and “and show every” → “and by default show every” (7.2 adds an optional `has_required_capabilities` filter) | Audit; item 2 |
| 21 | Benchmark | 4.3 Default Value (line 861) | “`WP_DEBUG = false` (secure by default).” → “When undefined, `WP_DEBUG` defaults to `false`, unless the environment type is `development`, or from WordPress 7.2 `local`, or `WP_DEVELOPMENT_MODE` is set.” Keep the next sentence | Audit; item 4 |
| 22 | Benchmark | 4.5 Default Value (line 963) | “since WordPress 3.7.” → “since WordPress 3.7, unless WordPress detects a version-control checkout (see Audit).” | Audit; item 5 |
| 23 | Benchmark | 5.6 Audit (after line 1366) | Add: “On WordPress 7.2 and later, also send an authenticated `GET` to `/wp-json/wp-abilities/v1/abilities/core/users-query/run` as a user without `list_users`, on a site with at least one published author. Verify that the authors and fields returned match site policy.” | Audit; lab pass |
| 24 | Hardening Guide | §3.2 (line 48) | “with 7.2 scheduled for December 8, 2026” → “and 7.2 on December 8, 2026” | Audit; release table |
| 25 | Hardening Guide | §6.1 CSP bullet (line 138) | “the block editor’s client-side media processing runs” → “the block editor’s client-side media processing (extended in 7.2 to the Media Library grid and Add New Media File screens) runs” | Audit; item 3 |
| 26 | Runbook | PHP placeholder (line 127) | “test 8.4 in staging first” → “test newer PHP versions in staging first” | Audit; PHP 8.6 dev note |
| 27 | Benchmark | 5.4 Remediation (line 1292) and Audit | After “Block author archive enumeration at the web server level or with a plugin.” add: “On WordPress 7.2 and later, include `/random/author/`, which a rule for `/author/` does not match, or turn the route off with `add_filter( 'wp_enable_random_content_redirect', '__return_false' );` and flush rewrite rules.” In the Audit, add a check that `curl -sI https://example.com/random/author/<known-author-slug>/` does not return a 302 | Codex; lab pass |

**Optional, left out of this round (2026-12-20):**

- A sentence in the Hardening Guide’s outbound-request or REST section on the media endpoint’s server-side URL fetch (see “Missed by the 7.1 review”).
- A mention of `rest_allowed_cors_methods` beside the existing REST exposure guidance.
- `core/users-query` added to Benchmark 5.9’s rationale.
- Hardening Guide §5.1 (line 111): after “enabled by default since 3.7” add “(not on a site run from a version-control checkout)”.
- A Style Guide glossary entry for client-side media processing, which the Benchmark, Hardening Guide, and Runbook all mention.

**Open questions from the audit, no wording proposed:**

- The Hardening Guide (line 52) and Benchmark (line 18) say security fixes go “back to 4.7”, as checked in October. The [7.1.5 release post](https://wordpress.org/news/2026/11/wordpress-7-1-5-release/) of November 18 still gives 4.7, so no change is needed now.
- The Hardening Guide’s §15.6 matrix and the Benchmark’s classification matrix list blocking user-enumeration routes as optional hardening, while Benchmark 5.4 is L1. The two can agree if the matrices say they mean blocking the routes outright, which 5.4 does not require. This predates 7.2.
- None of the rows changes the four documents’ front-matter dates or version numbers; set them with the release tags.

## Lab pass

**Run** on 2026-12-18 on a local WordPress Studio site (SQLite), updated from 7.1.5 to 7.2 with `wp core update`, with checksums verified. Requests went through `rest_do_request()` as each user, using a temporary Author with published, draft, and password-protected posts, an Administrator-owned private post, and a Subscriber. Not tested: the MCP Adapter and `wp ability`, which are not installed on that site, and Multisite.

| Check | Result |
|---|---|
| Abilities listed over REST (Administrator) | The six core abilities, each with `public` and `show_in_rest` true. Ipsum’s ability appears when Ipsum is active. Akismet’s appear only with an API key |
| Read-only abilities called with POST | 405 `rest_ability_invalid_method`. They must be run with GET |
| `core/users-query`, logged out | 401 |
| `core/users-query`, Subscriber | 200: the two users with published posts, with `id`, `name`, `link`, `slug`, and `avatar_urls`. Asking for `id`, `slug`, `email`, `username`, and `roles` returned only `id` and `slug` |
| `core/users-query` with a `roles` filter, Subscriber | 403 |
| Benchmark 5.6’s `rest_endpoints` example, Subscriber | `/wp/v2/users` 404; `core/users-query` 200 with the same two users |
| `core/content-query`, Subscriber | Published posts only. `draft` requested: 403. `private` requested: 200 with no items (the private post belongs to another user) |
| Password-protected post | Subscriber: rendered content empty, `protected` true, no raw fields. Author of the post: raw and rendered content |
| `core/settings-get` and `core/get-environment-info`, Subscriber | 403 |
| `/random/author/<slug>/`, logged out (2026-12-20) | Author with a published post: 302 to the post. Unknown slug: 404. `/?author=1&random` and `/?author_name=<slug>&random` also redirect to the post, and return 404 for an unknown author. With the Keel Defaults plugin active, which blocks author archives, all return 404 |

Lifecycle filters, against a test ability that declares only `required_capabilities` (`manage_options`), run as the Subscriber:

| Case | REST run endpoint | Direct `execute()` |
|---|---|---|
| No filter | 403 | `ability_invalid_permissions` |
| `wp_ability_permission_result` returns true | 200, executed | Executed |
| `wp_pre_execute_ability` returns a value | 403 | Returns the filter’s value; no permission check |
| Administrator, no filter | 200, executed | Executed |

These match the code read and the 7.1 findings: a permission-result filter overrides a missing required capability on every path, and the pre-execute filter bypasses the check only when the ability is executed directly.
