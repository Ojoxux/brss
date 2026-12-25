# brss — personal RSS reader in Blood

Date: 2026-12-25
Status: approved design (implementation pending)

## Goal

A self-hosted RSS reader, used daily, written in Blood. Besides being useful, it is a
stress test of Blood's web stack (`pkg/http`, `pkg/sql/sqlite`, `pkg/xml`, `pkg/html`,
`std.crypto`) and a source of `pain` / `bug` issues when language or library friction appears.

## Constraints

- Deployed as one native binary behind a TLS-terminating reverse proxy (Caddy/nginx).
- Binds `127.0.0.1:8080` by default (`--addr`), stores data in `--db /path/brss.db`.
- Single user, login required. Password set from the CLI (`--set-password`, reads from stdin
  or `BRSS_PASSWORD`); no registration page.
- `BRSS_SECURE_COOKIES=1` adds `Secure` to the session cookie (off by default for local use).

## Stack

- `pkg/http`: `http.App` layer, forms, cookies, SSE, static assets.
- `pkg/sql/sqlite`: persistence (SQLite via `pkg/bsqlite`), FTS5 for full-text search.
- `pkg/xml`: own RSS 2.0 / Atom 1.0 / RSS 1.0 parser with bounded scanning.
- `pkg/html`: server-rendered HTML with escaping.
- `std.crypto.argon2`: Argon2id password hashing; keyed/random tokens for sessions.

## Data model

- `users`: `id`, `password_hash`, `salt` (one row).
- `sessions`: `token_hash`, `created_at`, `expires_at`, `csrf_token`.
- `feeds`: `id`, `url`, `title`, `site_url`, `etag`, `last_modified`, `last_fetched_at`,
  `last_status`, `last_error`, `refresh_interval_min`.
- `entries`: `id`, `feed_id`, `guid`, `url`, `title`, `author`, `summary`, `content`,
  `published_at`, `fetched_at`, `read`, `starred`; `UNIQUE(feed_id, guid)`.
- `entries_fts`: FTS5 virtual table over title/summary/content (unicode61 + porter).

## Components

| File | Responsibility |
|---|---|
| `main.blood` | argument parsing, `--set-password`, startup, signal handling |
| `store.blood` | schema, migrations, queries |
| `feed.blood` | RSS/Atom parsing and date normalization (RFC 822, RFC 3339) |
| `fetch.blood` | conditional GET (ETag/Last-Modified), timeouts, size cap, error recording |
| `refresh.blood` | periodic refresh loop, parallel fetch via `WorkerPool`, SSE notifications |
| `auth.blood` | password set/verify, sessions, CSRF, login rate limiting |
| `web.blood` | routes and pages: login, inbox, article, search, feeds, OPML, SSE |
| `*_tests.blood` | unit tests for parser/store/auth, integration via `http.Call.Loopback` |

## Behavior

### Auth and security

- Argon2id hashes the password; sessions are random 32-byte tokens stored hashed, with expiry.
- Cookie is `HttpOnly; SameSite=Lax` (+ `Secure` when enabled).
- Every mutating POST carries a CSRF token from the session.
- Login attempts are rate limited.
- Feed HTML is never injected raw: summaries/content are escaped text for now (sanitizing
  later). External links use `rel="noopener noreferrer"`.
- Feed fetch failures (bad XML, timeout, HTTP error) are recorded per feed; the server stays up.

### Features (first version)

- Subscribe/unsubscribe, entry list, read/unread, star, unread counts.
- Periodic refresh plus manual refresh; SSE pushes new-entry and unread-count updates.
- Full-text search (FTS5) with filters by feed / unread / starred.
- OPML import and export.
- Keyboard shortcuts (j/k, o, u, s, /) and responsive layout for mobile.

## Delivery phases

1. Skeleton: manifest, `main`, `/healthz`, SQLite init, one test.
2. Auth: `--set-password`, login/logout, protected routes.
3. Feed management + fetch + RSS/Atom parser with fixtures.
4. Reading UI: list, read/star, unread counts, search.
5. Auto refresh + SSE, OPML import/export, keyboard/responsive polish.
6. Smoke test with real feeds via `blood run`; file issues for friction found.

## Testing

- Unit tests: feed parser fixtures (RSS 2.0, Atom, RDF/RSS 1.0, dates, CDATA, entities),
  store queries and FTS, auth/session/CSRF.
- Integration: `http.Call.Loopback` flows for login, feed CRUD, read/star, search, OPML.
- Manual: `blood run apps/brss -- --db ...` against real feeds and the browser.
