# kibbles feature map

Baseline map for **verify-kibbles**. Drive features with Pest Browser / Feature tests; keep durable proof under `artifacts/verify-kibbles/<run_id>/`.

Live skill directory: `.agents/skills/verify-kibbles`. `.cursor/skills` and `.claude/skills` symlink to `.agents/skills` — they are not a second map.

## Baseline preconditions

1. From the project root
2. `vendor/` present; `bun install` if `node_modules` missing
3. Preferred stack: `composer dev` (serve + queue + pail + Vite) at `http://localhost:8000`. Ready when `/up` is 200 and Vite is up (`public/hot`, or `public/build/manifest.json` if you built instead). Do not start `composer dev` from a skill — it is a foreground TUI.
4. Doctor green: `.agents/skills/verify-kibbles/bin/doctor` (default `http://localhost:8000`) → `/up` is 200, guest `/` is **302** to `/dashboard`, `/login` is 200
5. If Pest Browser errors about Playwright outdated/missing browsers: `bunx playwright install`
6. Ad-hoc curls use `http://localhost:8000`; Pest Browser boots its own server. Isolated serve: doctor `http://localhost:$PORT`, never `http://127.0.0.1:$PORT`. Optional alternate: Herd `http://kibbles.test` only if you pass that URL explicitly.
7. Auth fixtures: `User::factory()->withoutTwoFactor()->create()`. `DatabaseSeeder` calls `DemoSeeder` for local Games-show review; tests use factories. Factory default enables 2FA; omit `withoutTwoFactor()` and login goes to the 2FA challenge.
8. Do not modify `.env`. Keep `APP_URL=http://localhost:8000`. Passkey RP mismatch only if the browser host differs from `APP_URL` (e.g. Herd while APP_URL is localhost). Doctor runs `bin/check-passkey-host` and **fails** on mismatch — do not treat that browse URL as a working passkey path.
9. Public registration defaults **off** (`REGISTRATION_ENABLED=false` / Pennant `App\Features\Registration`). Tests that need signup call `Feature::define(Registration::class, true)`.

## Driving conventions

- **Primary harness:** `php artisan test --compact tests/Browser/...` and `tests/Feature/Controllers/...`. `bin/prove-*` stash `public/hot` around Pest so Vite HMR from `composer dev` does not break Inertia SSR (Browser and Feature page renders).
- Pest `@name` → element `data-test="name"` (e.g. `click('@login-button')`)
- Assert copy from real pages (`Log in to your account`, `Create an account`, `Profile information`, `Games`, …)
- Feature tests use `assertInertia` + route names (`login`, `register`, `dashboard`, `games.index`, `user-profile.edit`)

## Proof / skip reporting

- **Proof:** doctor log + test stdout + optional `tests/Browser/Screenshots/*.png` copied to `artifacts/verify-kibbles/<run_id>/`
- **Skip:** note blocked precondition (Vite not up, nothing on :8000, missing browser) — do not invent a parallel Playwright CLI
- Evidence must survive cleanup; never delete `artifacts/verify-kibbles/`

## Features

| Feature | Path | File |
|---------|------|------|
| Home (redirect) | `/` | [home.md](./home.md) |
| Login | `/login` | [login.md](./login.md) |
| Register | `/register` | [register.md](./register.md) |
| Forgot password | `/forgot-password` | [forgot-password.md](./forgot-password.md) |
| Reset password | `/reset-password/{token}` | [reset-password.md](./reset-password.md) |
| Email verification | `/verify-email` | [email-verification.md](./email-verification.md) |
| Two-factor | `/settings/two-factor` + challenge | [two-factor.md](./two-factor.md) |
| Dashboard | `/dashboard` | [dashboard.md](./dashboard.md) |
| Games | `/games` | [games.md](./games.md) |
| Play sessions | `/games/{game}` | [play-sessions.md](./play-sessions.md) |
| Bookmarks (saved links) | `/bookmarks` | [bookmarks.md](./bookmarks.md) |
| X (bookmarks) | `/x` + `/x-reviews` | [x-bookmarks.md](./x-bookmarks.md) |
| Random bookmark API | `/api/bookmarks/random` | [random-bookmark-api.md](./random-bookmark-api.md) |
| Share Sheet API | `/api/links` | [share-api.md](./share-api.md) |
| Tags | `/tags` | [tags.md](./tags.md) |
| Profile settings | `/settings/profile` | [profile-settings.md](./profile-settings.md) |
| Password settings | `/settings/password` | [password-settings.md](./password-settings.md) |
| Passkeys | `/settings/passkeys` | [passkeys.md](./passkeys.md) |
| Appearance | `/settings/appearance` | [appearance.md](./appearance.md) |

There is **no** welcome / marketing page. `welcome.md` and `tests/Browser/WelcomeTest.php` are gone.

## Coverage notes (maintain pass)

- **Home:** `Route::redirect('/', '/dashboard')`. Guest `/` → `/login`; verified `/` → `/dashboard`. Drive with `tests/Browser/HomeTest.php` and `bin/prove-home`.
- **Register:** Pennant kill-switch. Default env is off (403 on `/register`). Feature tests enable the flag in `beforeEach`. LayoutTest is nav smoke; full submit is `tests/Browser/RegistrationTest.php` (lands on `/verify-email`).
- **Login Browser submit:** `tests/Browser/SessionTest.php` (success → `/dashboard`; invalid password stays `/login` with `auth.failed`; 2FA recovery code → `/dashboard`).
- **Dashboard logout (Browser):** lands on `/login` immediately (home redirect chain). HTTP logout still `POST logout` → `/`.
- **Games:** user-owned catalog (`GameController`, unique title per user). **Show is the hub** — create/update redirect to `games.show`; edit is title + status. Drive with `GameControllerTest` + `JournalEntryControllerTest` + `RawgGameSearchControllerTest` + `GamesTest` + `GameCatalogTest` + `JournalEntriesTest` and `bin/prove-games`. Sidebar nav, not `AppHeader`.
- **Play sessions:** one open session per user on the show hub. Drive with `PlaySessionControllerTest` + `PlaySessionsTest`. Production DB is SQLite (generated `open_user_id` unique column, not a MySQL `is_open` column).
- **Bookmarks (saved links):** sidebar label, heading, and breadcrumb **Bookmarks** at `/bookmarks`. Add-link modal, cursor cards with tags/Remove, pending + failed Retry, SSRF-locked previews. Drive with `LinkControllerTest` + `LinkTagControllerTest` + `LinkPreviewControllerTest` + `FetchLinkPreviewTest` + `SaveLinkTest` (LAN save without a job, duplicate normalized URL) + `LinkPreviewClientTest` (loopback fixture, real curl, no `Http::fake`) + `LinksTest` and `bin/prove-bookmarks`. `FetchLinkPreview` reports the caught exception before Failed. Private/LAN URLs save and never fetch. Sidebar order is Dashboard, Games, Bookmarks, X.
- **X (bookmarks):** sidebar label, heading, and breadcrumb **X** at `/x`. Connect/disconnect/sync + Masonic masonry + cursor infinite scroll (20) + **Review** queue at `/x-reviews`. Drive with `XBookmarkControllerTest` + `XBookmarkSyncControllerTest` + `XBookmarkReviewControllerTest` + `XBookmarkTagControllerTest` + `TagControllerTest` + `TagUsageTest` + `XConnectionControllerTest` + `XBookmarksTest` + `XBookmarkReviewsTest` + `XBookmarkTagsTest` and `bin/prove-x-bookmarks`. Completing a real x.com grant needs `X_CLIENT_ID` / `X_CLIENT_SECRET`.
- **Random bookmark API:** token-authed `GET /api/bookmarks/random?tag=read` (`AuthenticateKibblesApi`, `throttle:60,1`). Bearer must match `config('services.kibbles_api.token')`. Set `KIBBLES_API_TOKEN` locally with `openssl rand -hex 32`. Never commit or print the value. Drive with `RandomBookmarkControllerTest` and `bin/prove-x-bookmarks`. Live curl needs the token in the serve process env, exactly one user, and a `read` tag. Session auth does not apply.
- **Share Sheet API:** token-authed `POST /api/links` (`AuthenticateKibblesApi:share`, `AuthenticateSoleOwner`, `throttle:30,1`). Bearer must match `config('services.kibbles_api.share_token')` (`KIBBLES_SHARE_TOKEN`), not the read token. 201 new / 200 duplicate / 422 bad URL / 401 otherwise. Drive with `StoreLinkControllerTest` and `bin/prove-share-api`. Shortcut steps live in [share-api.md](./share-api.md). Never print the token.
- **Tags:** user-owned, kibbles-only (`/tags` + `/bookmarks?tag=` + `/x?tag=`). Sidebar **Bookmarks** nests All / Untagged / tags; **X** nests All / Review / Untagged / tags. `/tags` rows show how many X posts and saved bookmarks use each tag (`Not used` when none). Drive with `LinksTest` + `XBookmarkTagsTest` + `TagControllerTest` + `TagUsageTest` + `LinkTagControllerTest` + `XBookmarkTagControllerTest` and `bin/prove-bookmarks` / `bin/prove-x-bookmarks`.
- **Profile delete:** `UserController@destroy` (`user.destroy`); Browser lands on `/login` after the home redirect.
- **Appearance GET:** `tests/Feature/Controllers/AppearanceTest.php` (guest → login, verified → Inertia `appearance/update`, unverified → `verification.notice`).
- **Verify-email notice UI:** `tests/Browser/EmailVerificationTest.php` (unverified dashboard visit).
- **2FA / passkeys:** Fortify views + custom settings pages. Password confirm required for both. Factory default has 2FA on.
- **Passkey host:** `bin/check-passkey-host` (doctor). Matching browse host → `passkey:host_ok`. Mismatched browse host is a hard fail.
- **Pest Browser plugin cache:** if `visit()` fails immediately with `WebSocket client is not connected`, `vendor/pest-plugins.json` is missing `Pest\Browser\Plugin` (Composer plugins skipped). Run `composer dump-autoload` with plugins enabled. As root, set `COMPOSER_ALLOW_SUPERUSER=1` or Composer disables plugins and does not write the file. This is not a missing Chromium binary.
