# Changelog

All notable changes to `siberfx/social-autopost` are documented here. This project follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and [Semantic Versioning](https://semver.org/).

## [Unreleased]

## [1.8.1] - 2026-12-07

### Changed
- Allows Guzzle 8 (`guzzlehttp/guzzle ^7.8||^8.0`). The package does not use Guzzle directly; the test suite and PHPStan pass on Guzzle 7 and 8.

## [1.8.0] - 2026-11-28

### Added
- The media download behind the LinkedIn and X uploads also reads a local file path. Apps that call the network clients directly (for example `Networks\LinkedIn\ImagesClient::upload()`) can pass media kept on their own server instead of a public URL. `LinkPost::image()` still takes a URL. A missing file fails without a retry.

### Fixed
- Connecting X no longer fails when X does not answer the account lookup after the token exchange. `/2/users/me` has a small daily limit on X's free tier, so a 429, a server error or a timeout keeps the new tokens, and the name and picture show up on the next status check. A token X refuses still fails the connection.
## [1.7.0] - 2026-11-28

### Added
- LinkedIn preview images on link posts: `LINKEDIN_IMAGE=thumbnail` (`networks.linkedin.image`) shows a post's image as the picture on the link card, uploaded through LinkedIn's Images API as the page posting it, so the link stays clickable. LinkedIn does not read the page's `og:image`, so link posts had no picture before. A thumbnail is best effort: an image that cannot be downloaded or uploaded is logged as a warning and the card goes out without it. A refused token still fails the share. The default stays `post`: the image becomes an image post, as before.

## [1.6.0] - 2026-11-28

### Added
- LinkedIn's Community Management API through `Social::linkedin()->community()`. You can list a page's posts, read a post (`post()`) and delete it (`deletePost()`). You can list, create, reply to and delete comments (`comments()`, `comment()`, `deleteComment()`), and list, add and remove reactions (`reactions()`, `react()`, `unreact()`). You can read a post's reaction and comment counts (`summary()`) and an organization page's followers and share statistics, lifetime or over a date range (`followers()`, `statistics()`). A post can be a URN or a LinkedIn `SharedPost` from the share history. Comments and reactions are made as one of the connection's pages, by default the page the share went to. A `401` shows the connection as expired, as a failed share does.
- `Social::linkedin()`: the LinkedIn driver, typed, for what only LinkedIn offers. It refuses a switched-off LinkedIn like the other facade methods. `LinkedInNetwork::community()` is there for code that injects the driver.
- New data objects `Comment`, `Reaction`, `SocialSummary` and `PageStatistics` under `Networks\LinkedIn\Community`, each with `toArray()`.
- `LINKEDIN_COMMUNITY=true` (`networks.linkedin.community`) also asks for `r_organization_social` and `rw_organization_admin` (`networks.linkedin.community_scopes`). Both need the Community Management API product.
- `LINKEDIN_COMMUNITY_PAGE` (`networks.linkedin.community_page`): the page `community()` works on when a call names none. `posts()`, `followers()` and `statistics()` take an optional page, and comments and reactions on a URN are made as this page. `defaultPage()` returns it: the configured page, else the first selected organization page, else the first one.
- `LINKEDIN_ORGANIZATION_IDS` (`networks.linkedin.organization_ids`): list only these LinkedIn organization pages, by id or URN, instead of every page the member administers. Applies on the next connect.
- `SharedPost::STATUS_DELETED`: `deletePost()` marks the LinkedIn share records of the deleted post with it, so they no longer count as posted.
- A Troubleshooting section in the README.

### Upgrading
- Nothing to migrate: `status` is a string column. To use the community calls, add the Community Management API product to your LinkedIn app, set `LINKEDIN_COMMUNITY=true` and reconnect LinkedIn.

## [1.5.1] - 2026-11-27

### Changed
- README badges: latest version, tests, PHP version, Laravel versions, downloads and license.

## [1.5.0] - 2026-11-27

### Changed
- PHP 8.2 and 8.3 are supported again: the package now requires PHP `^8.2` instead of `^8.4`. Laravel 12 runs on PHP 8.2+, Laravel 13 on PHP 8.3+. CI tests PHP 8.2 through 8.5.

### Upgrading
- Nothing to change.

## [1.4.0] - 2026-10-26

### Added
- `social:check-token` now runs by itself on the app's scheduler, daily at 08:00, so expiry warnings work without any setup. `check_token_schedule` takes another cron expression, or null to schedule it yourself.
- `Social::shareAt($model, $when, $network = null)` queues a share for a moment in the future — "post this Tuesday at 09:00". The job checks again when the time comes, so a model no longer live, a network since disconnected, or a model that already posted there post nothing. The history records the `scheduled` trigger.
- `social:retry [network] [--since=] [--dry-run]` queues the failed shares that never posted, so they are tried again. A failure whose model has since posted to that network (and page) is settled and left alone.
- `LinkPost::on($networks, $closure)` tailors one post per network — hashtags on LinkedIn, tighter copy for X, a caption for Instagram — without changing what the other networks post. The closure gets the post and returns the version that network publishes.
- Media on LinkedIn, X and Facebook: a `LinkPost` image is now uploaded and posted on LinkedIn (Images API) and X (`POST /2/media/upload`, needs the new `media.write` scope — reconnect to grant it; older connections post the text alone and log a notice), and posted as a Page photo on Facebook. A video becomes a Facebook Page video; LinkedIn and X keep the link or text until video support lands. Facebook downloads media from its URL itself; for LinkedIn and X the server downloads and uploads it (`http.upload_timeout`, default 120 seconds).
- Translations: every text people see (cards, buttons, flash messages, Telegram/Slack/mail notifications) now goes through the app locale. English ships built in; `php artisan vendor:publish --tag=social-autopost-lang` publishes `messages.php` to translate. Console output stays English.
- Mastodon driver: one account on your instance (`MASTODON_INSTANCE`), connected with OAuth 2 — register the app under Preferences → Development, no app review needed — posting to `/api/v1/statuses` with the text composed to 500 characters (URLs count as 23), the post's image uploaded and attached, an `Idempotency-Key` so a retry never posts twice, and `MASTODON_VISIBILITY` for who sees the statuses. The token does not expire.
- Bluesky driver: no OAuth app and no consent screen — set `BLUESKY_IDENTIFIER` and an app password (`BLUESKY_APP_PASSWORD`, made under Settings → Privacy and security) and "Connect" signs in on the server. Posts carry the link as an external embed card with the post's image as its thumbnail, link facets in the 300-character text, and a session that refreshes itself — or simply signs in again — when it expires. `BLUESKY_SERVICE` points at another PDS.
- `social:doctor [--ping]` checks the setup where it usually goes wrong: missing credentials, the callback URL to register per network, connections and their expiry (`--ping` asks the networks), the `manage-social-autopost` gate, the tables, the queue and the notification channels. Exit code 1 when an enabled network cannot work as configured.

### Changed
- X connections now ask for the `media.write` scope, so posts can carry an image. A connection made before this posts the text alone (with a logged notice) until the account connects again.
- `social:check-token` runs daily at 08:00 by itself when the app uses the scheduler; set `check_token_schedule` to another cron expression, or null for the old behaviour (scheduling it yourself).

### Upgrading
- Nothing to migrate. Reconnect X to grant `media.write` when posts should carry images. To translate the UI, publish the new language lines: `php artisan vendor:publish --tag=social-autopost-lang`.

## [1.3.0] - 2026-10-26

### Added
- Per-network rate limits for queued shares: set `networks.{key}.rate_limit` to `['posts' => n, 'per_seconds' => s]` and jobs over the limit go back to the queue and wait their turn — an import or backfill trickles out instead of burning a small quota (X's free tier allows 17 posts a day). `job.retry_for` (seconds) gives throttled jobs time instead of spending `job.tries` on queue round trips.
- `job.unique_for` configures how long the one-job-per-model-and-network lock may outlive a job that never ran (previously fixed at 600 seconds).
- Share history pruning: set `prune_after_days` and schedule `model:prune --model=Siberfx\SocialAutopost\Models\SharedPost`. A pruned share is forgotten: sharing the model again posts again. Off (null) by default.

## [1.2.0] - 2026-10-15

### Added
- Pages: LinkedIn and Facebook connections now list every page the account can post to, and people choose one or more of them. Every share goes to each selected page. The connection (`toArray()`, `GET /social/connections`, the `Connected` event) carries `pages` (`id`, `type`, `name`, `picture`, `selected`) and `selected_pages`. Page tokens never leave the server.
- `GET /social/{network}/pages` and `PUT /social/{network}/pages` (`{"pages": [...]}`) to read and choose the pages. They answer 404 for a network without pages and 422 for an empty or unknown choice; a plain HTML form is redirected back with a message.
- Facade: `hasPages()`, `pages()`, `selectedPages()`, `selectPages()`, `shareToPage()`, `shareToPages()`, and `wasPosted($model, $network, $page)`.
- LinkedIn organization pages: with `LINKEDIN_ORGANIZATIONS=true` the login also asks for `r_organization_admin` and `w_organization_social` (`networks.linkedin.organization_scopes`), and the pages where the member is an administrator or content administrator are listed next to their profile. Needs LinkedIn's Community Management API product. If LinkedIn will not list them, connecting still succeeds with the profile only and a warning is logged.
- Facebook keeps every Page the account manages, each with its own Page token, so one connection can post to several Pages.
- `Contracts\HasPages`: an optional interface for networks with more than one place to post. Networks that only implement `SocialNetwork` are unaffected.
- A `target` column on `social_posts` records the page each share went to (`update_social_posts_table_add_target` migration, `SharedPost::forTarget()`).
- The connection cards show a "Post to" checkbox list when there is more than one page. The Livewire card saves it with a `selectPages` action.
- Signed share requests accept `pages[]` to post to other pages for that one share. `social:share` takes `--page=` (repeatable), and `social:status` lists each network's pages with the selected ones marked.
- `SocialProps::connection()` adds `urls.pages` for networks with pages. The React and Vue `social.ts` examples have the page types and a `selectPages(card, ids)` helper.

### Changed
- Right after connecting, the selection matches the old behaviour: the LinkedIn profile, and on Facebook the `FACEBOOK_PAGE_ID` Page or the first managed Page. `FACEBOOK_PAGE_ID` now only sets that first selection.
- When one page fails, the other pages still post and the failure is recorded for that page. A named-network share throws only when every page failed. A queued share retries only the pages that have not posted yet.
- `share()` returns one `SharedPost` per network and page. `shareTo()` posts to every selected page and returns the first posted record.

### Upgrading
- Publish and run the new migration: `php artisan vendor:publish --tag=social-autopost-migrations && php artisan migrate`. Connections stored by 1.1 keep working without reconnecting. Reconnect to list more pages. Until the migration runs, shares still work, but the page is not recorded.

## [1.1.2] - 2026-10-12

### Changed
- README: the "React and Vue" section now walks through copying the components and building `SocialProps` on the server, with React and Vue usage for a connections page and share buttons, the non-Inertia variant, and the JSON each card returns.

## [1.1.1] - 2026-10-12

### Added
- `php artisan social:page` writes a ready-made "Social connections" page, with a card for every enabled network and the callback URLs to register. It can be standalone or use your layout (`--layout`), and can use Blade or Livewire cards (`--livewire`).
- React and Vue support: `GET /social/connections` returns every enabled network's card as JSON, and `SocialProps::connections()`, `::share($model, $network)` and `::flash()` build the same data as Inertia props. Ready-to-copy TypeScript components (`SocialConnections`, `ShareButton`) for React and Vue are in `examples/`.
- Connection cards show a short setup note where a network needs one: Instagram and TikTok posts need media, and TikTok only allows private posts until it audits your app. Override with `networks.{key}.hint`, or set `''` to hide it.

### Fixed
- Disconnecting Instagram no longer promises a revocation Instagram cannot make. The question and the message now say to remove the app under Instagram → Settings → Apps and websites (`networks.{key}.disconnect_note` for other networks).
- Black logos (X, TikTok) are inverted in dark mode on the Tailwind card, so they no longer disappear.
- The Bootstrap card's logo keeps its size outside a flex container.

## [1.1.0] - 2026-10-12

### Added
- Instagram driver (Instagram API with Instagram Login): posts an image, or a video as a Reel, to a Business or Creator account through a media container, waiting for Instagram to process it. The 60-day token refreshes itself once fewer than 30 days remain. `INSTAGRAM_ENABLED`, `INSTAGRAM_AUTOPOST`, `INSTAGRAM_CLIENT_ID`, `INSTAGRAM_CLIENT_SECRET`.
- TikTok driver (Login Kit and Content Posting API, Direct Post): posts a video, or an image as a photo post, pulled from its URL. Follows the creator's privacy options and comment, duet and stitch settings; the day-long access token refreshes itself. `TIKTOK_ENABLED`, `TIKTOK_AUTOPOST`, `TIKTOK_CLIENT_KEY`, `TIKTOK_CLIENT_SECRET`, `TIKTOK_PRIVACY_LEVEL`.
- `LinkPost::image()` and `LinkPost::video()`: the media Instagram and TikTok post. LinkedIn, X and Facebook ignore them. A post without media fails on Instagram and TikTok with a clear, non-retryable error.

### Fixed
- The published `ShareableModel` stub had broken class names (`Siberfx\social networkAutopost\…`) and would not compile.

## [1.0.0] - 2026-10-11

### Added
- One package for LinkedIn, X and Facebook, with a shared core: `SocialNetwork` contract, `ShareableOnSocial` contract, `PostsToSocial` trait, `LinkPost`, `SharedPost` history and encrypted `ConnectionStore`.
- Per-network switches: `enabled` (off hides the network everywhere) and `autopost` (queue when a model goes live).
- The `Social` facade: `enabled()`, `isEnabled()`, `isConnected()`, `connection()`, `connect()`, `disconnect()`, `share()`, `shareTo()`, `queue()`, `wasPosted()`, `targets()`.
- Failure isolation: sharing to all networks records each failure and keeps going.
- Routes under `social/{network}/…`, answering 404 for a switched-off or unknown network; the gate guards every route.
- Events `Connected`, `Disconnected`, `Shared`, `ShareFailed`, `TokenExpiringSoon`, each carrying the network key.
- Commands `social:install`, `social:status`, `social:disconnect`, `social:share`, `social:check-token`, `social:test-notification`.
- Telegram, Slack and email notifications; every message names the network.
- Blade and Livewire connection cards and share buttons (Tailwind and Bootstrap 5), with the network's colour and logo; headless mode with `SOCIAL_UI=false`.

- LinkedIn driver (OpenID Connect sign-in, Posts API link posts with LittleText escaping), ported from `siberfx/linkedin-autopost`.
- X driver (OAuth 2.0 with PKCE, refresh token rotation, 280-character composition with URLs counted as 23), ported from `siberfx/x-autopost`.
- Facebook driver (Facebook Login, Page selection, Page feed posts, `debug_token` status), ported from `siberfx/facebook-autopost`.
- Add a network by implementing `SocialNetwork` and adding one config entry.

### Notes
- Replaces `siberfx/linkedin-autopost`, `siberfx/x-autopost` and `siberfx/facebook-autopost`. Callback URLs move to `/social/{network}/callback`, connections are not carried over, and `FACEBOOK_AUTO_POST` is renamed `FACEBOOK_AUTOPOST`. See the README's upgrade section.
