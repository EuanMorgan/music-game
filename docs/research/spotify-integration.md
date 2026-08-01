# Spotify + MusicBrainz integration research (Hitster-style game)

Researched 2026-08-01 against primary sources only (developer.spotify.com, musicbrainz.org / wiki.musicbrainz.org, plus live MusicBrainz API calls). Spotify's developer platform changed materially in 2025–2026; every relevant change is noted with its source.

## TL;DR

A host-only, self-hosted TypeScript app can authenticate with Authorization Code + PKCE (no client secret; HTTPS redirect URI required — `localhost` is banned, loopback IPs allowed), but must handle two hard operational realities: refresh tokens now expire 6 months after the original authorization (re-login required), and Development Mode — where this app will live forever, since extended quota now requires a registered business with 250k MAU — was tightened in February/March 2026 to 5 allowlisted users, one Client ID per developer, a Premium-holding owner, and (for new apps) a reduced endpoint set that drops the batch `GET /tracks` endpoint and caps search at `limit=10`. The core game problem is confirmed at the API level: a Spotify track has **no release date of its own** — it only inherits `album.release_date`, so remaster/compilation albums yield wrong years. The strongest mitigation is cross-referencing MusicBrainz, whose recording entities carry a `first-release-date` and which supports lookup by ISRC (Spotify exposes `external_ids.isrc`) at 1 request/second with a meaningful User-Agent; artist+title recording search with the `firstreleasedate` field is the fallback when a remaster's new ISRC isn't linked to the original recording. A manual host-correction step remains advisable as the last line of defense.

---

## Auth (Authorization Code + PKCE)

**Flow.** Authorization Code with PKCE is Spotify's recommended flow where a client secret cannot be safely stored (SPAs, mobile; equally valid for a self-hosted web app). Steps: generate a 43–128 char code verifier, SHA-256 it into a code challenge (`code_challenge_method=S256`), send the user to `/authorize` with the challenge, exchange the returned code at `/api/token` with the original `code_verifier`. **No client secret is needed** — the verifier replaces it. ([PKCE tutorial](https://developer.spotify.com/documentation/web-api/tutorials/code-pkce-flow))

**Implicit grant is dead.** Apps had to migrate off the implicit grant flow to Authorization Code (+PKCE) by **27 November 2025**; non-migrated apps stopped working. ([OAuth migration reminder, Oct 2025](https://developer.spotify.com/blog/2025-10-14-reminder-oauth-migration-27-nov-2025))

**Redirect URI rules** (enforced for new apps since 9 April 2025, all apps since November 2025):
- HTTPS is required — "Use HTTPS for your redirect URI, unless you are using a loopback address, when HTTP is permitted."
- `localhost` **is not allowed**; use explicit loopback IPs: `http://127.0.0.1:PORT` or `http://[::1]:PORT`. Loopback addresses may omit the port at registration (dynamic ports allowed for loopback only).
- Otherwise the URI must match the registered value exactly (case, trailing slashes).
([Redirect URI concept doc](https://developer.spotify.com/documentation/web-api/concepts/redirect_uri); [OAuth migration reminder](https://developer.spotify.com/blog/2025-10-14-reminder-oauth-migration-27-nov-2025))

For this app (custom domain + HTTPS on Coolify) the production redirect URI is fine as-is; use `http://127.0.0.1:PORT/callback` (not `localhost`) for local dev.

**Token lifetime and refresh.**
- Access tokens expire after 1 hour (`expires_in: 3600`). ([Refreshing tokens](https://developer.spotify.com/documentation/web-api/tutorials/refreshing-tokens))
- Refresh with `grant_type=refresh_token`; PKCE apps send `client_id` in the body, no secret. ([Refreshing tokens](https://developer.spotify.com/documentation/web-api/tutorials/refreshing-tokens))
- **Rotation is possible but not guaranteed**: "When refreshing an access token, the response might not include a new refresh token. If it does not, continue using the existing token." So: always overwrite the stored refresh token if a new one arrives, else keep the old one. ([PKCE tutorial](https://developer.spotify.com/documentation/web-api/tutorials/code-pkce-flow))
- **NEW (June 2026): refresh tokens expire 6 months after the user's original authorization.** Refreshing an access token does **not** extend this; only a fresh user authorization restarts the 6-month clock. On expiry the token endpoint returns `400` with `invalid_grant` — discard the token and send the user through login again. Applies to Authorization Code and PKCE flows (not Client Credentials). Enforcement: new apps from 18 June 2026, existing apps from 20 July 2026. ([Refresh token expiration blog](https://developer.spotify.com/blog/2026-06-18-refresh-token-expiration))

Practical consequence: the host will need to re-login roughly twice a year even if the app refreshes tokens diligently. Build the "session expired, sign in with Spotify again" path as a normal flow, not an error case.

## Scopes

| Need | Scope(s) | Source |
|---|---|---|
| Read the host's own/private playlists (`GET /me/playlists`, playlist contents) | `playlist-read-private` — "Read access to user's private playlists." The Get Current User's Playlists endpoint lists exactly this scope. | [Scopes](https://developer.spotify.com/documentation/web-api/concepts/scopes); [Get Current User's Playlists](https://developer.spotify.com/documentation/web-api/reference/get-a-list-of-current-users-playlists) |
| Include collaborative playlists | `playlist-read-collaborative` — "Include collaborative playlists when requesting a user's playlists." | [Scopes](https://developer.spotify.com/documentation/web-api/concepts/scopes) |
| Web Playback SDK (in-browser player) | `streaming` — "Control playback of a Spotify track. This scope is currently available to the Web Playback SDK." Requires Premium. | [Scopes](https://developer.spotify.com/documentation/web-api/concepts/scopes) |
| Control playback via Web API Connect endpoints (`/me/player/*`) | `user-modify-playback-state` (write), `user-read-playback-state` (read player state + devices), optionally `user-read-currently-playing` | [Scopes](https://developer.spotify.com/documentation/web-api/concepts/scopes) |

- UNVERIFIED: older SDK docs required `user-read-email` and `user-read-private` alongside `streaming` for the Web Playback SDK. The current getting-started tutorial does not state a scope list at all ([SDK getting started](https://developer.spotify.com/documentation/web-playback-sdk/tutorials/getting-started)), and the scopes page ties only `streaming` to the SDK. Request all three defensively, or test with `streaming` alone.

**Web Playback SDK notes** ([SDK overview](https://developer.spotify.com/documentation/web-playback-sdk)):
- Requires a Spotify **Premium** subscription ("mobile only types of premium subscriptions are excluded").
- The current docs list Chrome, Firefox, Safari and Edge on desktop (macOS/Windows/Linux) **and mobile (Android, iOS)**. iOS caveat: playback does not start automatically after transferring playback — the user must interact with the page first (autoplay policy).
- The SDK creates "a local Spotify Connect device in your browser", which you then target with the Connect endpoints (`PUT /me/player` to transfer, `PUT /me/player/play` to start).
- Playback uses encrypted media; the docs call out cross-origin-iframe/encrypted-media restrictions in Chrome and possible interference from privacy extensions. UNVERIFIED detail: the docs do not explicitly name Widevine/EME as a requirement, but the encrypted-media notes imply the browser must support EME DRM.
- Commercial use of the SDK requires Spotify's prior written approval.

Since only the host plays audio, the SDK runs only in the host's (desktop) browser — the simplest and best-supported case.

## Development mode & quota constraints

This section changed a lot recently. Current state per the [Quota modes doc](https://developer.spotify.com/documentation/web-api/concepts/quota-modes) and the [February 2026 platform-security blog post](https://developer.spotify.com/blog/2026-02-06-update-on-developer-access-and-platform-security):

- **User cap: 5** (down from the historical 25). "Up to 5 authenticated Spotify users can use an app that is in development mode." Each user must be allowlisted via Dashboard → app → Settings → **User Management** tab, entering the user's **name and Spotify account email**. Un-allowlisted users get `403` on API calls.
- **App owner must hold Spotify Premium** to use Development Mode.
- **One Development Mode Client ID per developer** was imposed in Feb 2026 — then relaxed in **July 2026 to 25 Client IDs per account**, with all Development Mode Client IDs **sharing a single per-account quota**; quota exhaustion returns `429` with a JSON body whose `reason` is `"QUOTA_EXCEEDED"` (distinct from rate limiting). ([Quota updates blog, July 2026](https://developer.spotify.com/blog/2026-07-23-web-api-quota-updates); [July 2026 changelog](https://developer.spotify.com/documentation/web-api/references/changes/july-2026))
- **Enforcement dates:** new Client IDs from 11 Feb 2026; existing integrations had to meet the Premium/user-cap/Client-ID rules from 9 March 2026. Endpoint-set restrictions were **postponed for existing integrations** but apply to new Client IDs. ([Feb 2026 blog](https://developer.spotify.com/blog/2026-02-06-update-on-developer-access-and-platform-security))
- **Reduced endpoint set for Development Mode (new apps)** per the [February 2026 changelog](https://developer.spotify.com/documentation/web-api/references/changes/february-2026): still available — Get Playlist, Get Current User's Playlists, Get Playlist Items, Get Track, Get Album, Search, and the player endpoints (Transfer Playback, Start/Resume Playback, Get Playback State). Removed — batch **Get Several Tracks** (`GET /tracks`) and **Get Several Albums** (`GET /albums`). Search `limit` reduced from max 50 to **max 10** (default 5). (Fetched via summarizer; re-verify the exact endpoint list on that page before coding against it.)
- **November 2024 deprecations** (apply to apps created on/after 27 Nov 2024 and dev-mode apps without a pending extension request; pre-existing extended-quota apps unaffected): Related Artists, **Recommendations**, **Audio Features**, **Audio Analysis**, Get Featured Playlists, Get Category's Playlists, **30-second preview URLs** (in multi-get responses), and algorithmic/Spotify-owned editorial playlists. ([Nov 2024 blog](https://developer.spotify.com/blog/2024-11-27-changes-to-the-web-api)) The Get Playlist reference now marks `preview_url` (and `popularity`) as deprecated ([Get Playlist](https://developer.spotify.com/documentation/web-api/reference/get-playlist)). For this game: no 30-sec previews — full playback via the SDK/Connect is the only Spotify-sanctioned audio path, which the design already assumes. Audio-features/recommendations were never needed.
- **Extended quota mode is effectively unreachable for a hobby app.** Since May 2025, applicants must be an established, legally registered **business** (individuals cannot apply), with a launched service, **≥250,000 MAU**, presence in key Spotify markets, and demonstrated commercial viability; applications go through a form using a company email, reviewed in up to six weeks. ([Quota modes](https://developer.spotify.com/documentation/web-api/concepts/quota-modes))

**Implication:** this app will stay in Development Mode permanently. That is workable — only the **host** authenticates with Spotify, so the 5-user allowlist covers the owner plus a few friends who might host games. Guests/players never touch Spotify auth. Design the architecture so nothing but the host session ever calls Spotify.

## Rate limits

**Spotify Web API** ([Rate limits doc](https://developer.spotify.com/documentation/web-api/concepts/rate-limits)):
- Calculated over a **rolling 30-second window**; no hard number is published.
- Exceeding it returns **429**, normally with a **`Retry-After`** header (seconds). Back off accordingly.
- Development Mode has a **lower** limit than extended quota mode ("Apps in this mode have a rate limit that is much higher than apps in development mode").
- Advice given: use batch endpoints (note: batch `GET /tracks`/`GET /albums` are removed for new dev-mode apps per the Feb 2026 changelog — playlist reads return full track objects anyway), lazy-load on user action, watch the Dashboard for spikes.
- Separately, per-account **quota** exhaustion (July 2026) also returns 429 but with JSON `reason: "QUOTA_EXCEEDED"` — distinguish the two when handling 429s. ([Quota updates blog](https://developer.spotify.com/blog/2026-07-23-web-api-quota-updates))

**MusicBrainz API** ([Rate limiting doc](https://musicbrainz.org/doc/MusicBrainz_API/Rate_Limiting), content retrieved from the official MusicBrainz wiki, which backs the /doc pages):
- Per source IP: **average 1 request/second**. Exceeding it means **all** requests are declined with **503** until the rate drops — "if your requests are coming in at 4 requests per second … we decline 100% of them, until the rate drops to 1 per second or lower."
- A **meaningful User-Agent is required**, with enough info to contact the maintainer: `Application name/<version> ( contact-url-or-email )`, e.g. `MusicGame/1.0 ( morganeuan3@gmail.com )`. Blank/generic UAs ("Java", "Python-urllib", …) are treated as "anonymous" and share a global throttle pool.
- Don't schedule bulk jobs at fixed clock times; don't poll for metadata changes.

Practical consequence: enriching a 100-track playlist via MusicBrainz takes ~2–4 minutes at 1 req/s (1–2 calls per track). Do it once at deck-import time, cache results persistently (MusicBrainz explicitly discourages re-polling), and show progress in the UI.

## The release-year accuracy problem

Confirmed against the API references:

- The **album** object has `release_date` — "The date the album was first released" — and `release_date_precision` (`year` | `month` | `day`), plus `album_type` (`album` | `single` | `compilation`). ([Get Album](https://developer.spotify.com/documentation/web-api/reference/get-an-album))
- The **track** object has **no release-date field of its own**; date information exists only on the nested `album` object. Tracks carry `external_ids` with **`isrc`** (also `ean`, `upc`). ([Get Track](https://developer.spotify.com/documentation/web-api/reference/get-track))
- There is **no "original release date" field anywhere in the Spotify Web API** — nothing in the album/track references exposes one.
- `linked_from` appears only when **Track Relinking** substitutes a market-appropriate track; it holds the originally requested track's ID/URI. Operate on the `linked_from` ID for follow-up operations. ([Track Relinking](https://developer.spotify.com/documentation/web-api/concepts/track-relinking)) Relinking is about market availability, not remasters — it does not help find original years, but it does mean track IDs are not stable identity keys; ISRC or (name, artist) is a better join key.

So: a 1969 song pulled from a "Greatest Hits (2015 Remaster)" playlist entry reports `release_date: 2015`. This is inherent to the data model, not a bug to work around within Spotify's own metadata.

### Mitigation details

**(a) Album-type sanity check (Spotify only).** `album_type` distinguishes `album`/`single`/`compilation` ([Get Album](https://developer.spotify.com/documentation/web-api/reference/get-an-album)); simplified album objects in some listings also carry `album_group` including `appears_on` (UNVERIFIED for the exact endpoints that return `album_group` — it is documented on artist-albums style responses, not playlist reads). This flags *compilations* but does nothing for remastered *original albums* (still `album_type: album` with the remaster date). Useful only as a confidence signal.

**(b) Spotify search for earliest release (heuristic).** The search endpoint supports **field filters** in `q`: "The available filters are `album`, `artist`, `track`, `year`, `upc`, `tag:hipster`, `tag:new`, `isrc`, and `genre`." The `year` filter accepts a single year **or a range (e.g. `1955-1960`)** and works when searching albums, artists, and tracks; `isrc` and `track` filters apply to track searches. ([Search reference](https://developer.spotify.com/documentation/web-api/reference/search)) Strategy: search `track:"<name>" artist:"<artist>"`, collect `album.release_date` across results, take the minimum. Limitations: new dev-mode apps get `limit` ≤ 10 ([Feb 2026 changelog](https://developer.spotify.com/documentation/web-api/references/changes/february-2026)), so the earliest release may not be in the result window; re-recordings ("Taylor's Version"), live versions, and covers pollute matches; Spotify's catalog often simply lacks the original-year album (only the remaster exists). The `year` filter helps verify a candidate year ("does this track exist on any album in 1965-1975?") more than discover one.

**(c) MusicBrainz cross-reference (the strong option).**
- Base URL `https://musicbrainz.org/ws/2/`; core entities include `recording`; JSON via `fmt=json`. ([MusicBrainz API doc](https://musicbrainz.org/doc/MusicBrainz_API))
- **ISRC lookup**: `GET /ws/2/isrc/{isrc}` — "An `isrc` lookup returns a list of recordings, the 'inc=' arguments supported are identical to a lookup request for a recording." ([MusicBrainz API doc](https://musicbrainz.org/doc/MusicBrainz_API), Non-MBID Lookups section)
- Recording responses include **`first-release-date`**. Verified with a live call (2026-08-01): `GET https://musicbrainz.org/ws/2/isrc/GBAYE0601498?fmt=json` returns the "Yellow Submarine" recording with `"first-release-date": "1966-08-05"` — and notably that one recording carries **four ISRCs** (`GBAYE0000934`, `GBAYE0601498`, `GBAYE0601677`, `GBAYE6600041`), i.e. MusicBrainz editors have merged later remaster ISRCs onto the original recording, which is exactly what makes this lookup resolve remasters to the true year *when the community has done that linking*.
- **ISRC caveat**: remastered/re-released tracks are frequently assigned **new ISRCs**; if MusicBrainz has the new ISRC attached only to a separate "2015 remaster" recording (or not at all), the lookup returns the remaster's date or 404. (The remaster-gets-new-ISRC practice is industry convention — UNVERIFIED against a primary MusicBrainz/IFPI page in this pass; the multi-ISRC recording above is direct evidence that distinct ISRCs exist per remaster.)
- **Fallback — recording search**: the recording search index includes `artist` / `artistname`, `recording` (title), `isrc`, and **`firstreleasedate`** — "the release date of the earliest release including this recording (e.g. \"1980-01-22\")" — plus useful filters like `primarytype`, `secondarytype`, `status`, and `video`. ([Recording search fields](https://musicbrainz.org/doc/MusicBrainz_API/Search)) Verified live: `GET /ws/2/recording?query=recording:"Come Together" AND artist:"The Beatles"&fmt=json` returns scored matches; take the top-scored non-video match and read its `first-release-date`. Score-threshold + duration comparison (`dur` field, Spotify `duration_ms`) guards against wrong matches.
- Rate limit 1 req/s + mandatory identifying User-Agent as above ([Rate limiting](https://musicbrainz.org/doc/MusicBrainz_API/Rate_Limiting)).

**(d) Manual host correction.** Pure game-level feature: after deck import, show the host each track's resolved year + source (Spotify album vs MusicBrainz vs heuristic) and let them override before the game starts. Hitster's physical cards are themselves curated this way. No API involvement; also the only fix for genuinely ambiguous cases (re-recordings, covers, regional releases).

## Mitigation options compared

| Option | What it fixes | Effort | Failure modes |
|---|---|---|---|
| (a) `album_type` check (Spotify) | Flags compilations/greatest-hits for closer scrutiny | Trivial (data already in playlist response) | Remasters of original albums still pass as `album`; no correct year produced, only a warning signal |
| (b) Spotify search, earliest `release_date` | Finds original-album year when Spotify still carries the original release | Low-medium (1+ search per track; dev-mode `limit` ≤ 10) | Original album absent from catalog (remaster-only); re-recordings/live/covers pollute matches; burns Spotify rate budget |
| (c1) MusicBrainz ISRC lookup → `first-release-date` | Authoritative original year when the ISRC is linked to the original recording | Medium (1 req/s pipeline + caching) | Remaster ISRC unknown to MB or attached to a separate remaster recording → remaster date or 404; ~2-4 min for a 100-track deck |
| (c2) MusicBrainz recording search (artist+title) → `first-release-date` | Covers ISRC misses; resolves remasters via the canonical recording | Medium (same pipeline; needs match-scoring logic) | Fuzzy matching can pick the wrong recording (covers, live, same-titled songs); MB data gaps for obscure tracks |
| (d) Manual host correction UI | Everything the automated layers miss; final authority | Medium (UI + persisted overrides) | Host effort scales with deck size; host may not know the right year either |

These compose naturally as a pipeline: playlist read → ISRC lookup (c1) → on miss/suspect result, recording search (c2) → sanity-check against Spotify earliest-release (b) and `album_type` (a) → present to host for confirmation (d), caching every resolved year.

## Recommendations

(Recommendations only — final decisions belong to the repo owner.)

1. **Auth**: Authorization Code + PKCE, no client secret stored server-side; production redirect URI on the Coolify HTTPS domain, `http://127.0.0.1:PORT/callback` for local dev (never `localhost`). Persist the refresh token, always adopt a rotated one when returned, and treat `invalid_grant` as "host must sign in again" — expected at least every 6 months.
2. **Scopes**: request `playlist-read-private playlist-read-collaborative streaming user-read-playback-state user-modify-playback-state` (add `user-read-email user-read-private` if SDK init fails without them — see UNVERIFIED note).
3. **Accept permanent Development Mode**: allowlist the owner + any friend who will *host* games (max 5); keep every Spotify call on the host session only. Don't plan on extended quota.
4. **Playback**: Web Playback SDK in the host's desktop browser as the Connect device; drive it with the player endpoints. Require a click to start audio (also satisfies iOS/Chrome autoplay rules).
5. **Release years**: build the layered resolver (c1 → c2 → b/a sanity check → d manual confirm) at *deck-import time*, cache aggressively (MusicBrainz asks you not to re-poll), and store the year + provenance per track so the host UI can show why a year was chosen.
6. **Rate handling**: one shared 429 handler honoring `Retry-After`, distinguishing `QUOTA_EXCEEDED`; a 1 req/s token-bucket queue and a proper `MusicGame/x.y (contact email)` User-Agent for MusicBrainz.
7. **Re-verify before build**: the exact Development Mode supported-endpoint list on the [February 2026 changelog](https://developer.spotify.com/documentation/web-api/references/changes/february-2026) (this research fetched it via a summarizer; the batch-endpoint removals and search-limit cut materially affect implementation).

## Sources

Spotify (developer.spotify.com):
- https://developer.spotify.com/documentation/web-api/tutorials/code-pkce-flow — PKCE flow, no client secret, refresh token note
- https://developer.spotify.com/documentation/web-api/tutorials/refreshing-tokens — refresh mechanics, 1-hour access tokens
- https://developer.spotify.com/blog/2026-06-18-refresh-token-expiration — 6-month refresh-token expiry, `invalid_grant`
- https://developer.spotify.com/documentation/web-api/concepts/redirect_uri — HTTPS requirement, loopback rules, `localhost` ban
- https://developer.spotify.com/blog/2025-10-14-reminder-oauth-migration-27-nov-2025 — implicit-grant removal, Nov 2025 deadline
- https://developer.spotify.com/documentation/web-api/concepts/scopes — scope descriptions
- https://developer.spotify.com/documentation/web-api/reference/get-a-list-of-current-users-playlists — `playlist-read-private` requirement
- https://developer.spotify.com/documentation/web-playback-sdk — SDK requirements, browsers, Premium, Connect device
- https://developer.spotify.com/documentation/web-playback-sdk/tutorials/getting-started — SDK setup (no scope list stated)
- https://developer.spotify.com/documentation/web-api/concepts/quota-modes — 5-user dev mode, allowlisting, extended-quota criteria (250k MAU, business only)
- https://developer.spotify.com/blog/2026-02-06-update-on-developer-access-and-platform-security — Feb/Mar 2026 dev-mode tightening
- https://developer.spotify.com/documentation/web-api/references/changes/february-2026 — dev-mode supported endpoints, search limit 10, batch endpoints removed
- https://developer.spotify.com/blog/2026-07-23-web-api-quota-updates — 25 Client IDs, per-account quota, `QUOTA_EXCEEDED` 429
- https://developer.spotify.com/documentation/web-api/references/changes/july-2026 — July 2026 changelog
- https://developer.spotify.com/blog/2024-11-27-changes-to-the-web-api — Nov 2024 endpoint deprecations incl. preview URLs
- https://developer.spotify.com/documentation/web-api/concepts/rate-limits — rolling 30s window, 429/Retry-After, dev-mode lower limits
- https://developer.spotify.com/documentation/web-api/reference/get-an-album — `release_date`, `release_date_precision`, `album_type`
- https://developer.spotify.com/documentation/web-api/reference/get-track — no track-level release date; `external_ids.isrc`; `linked_from`
- https://developer.spotify.com/documentation/web-api/reference/get-playlist — playlist track payload, deprecated `preview_url`
- https://developer.spotify.com/documentation/web-api/reference/search — field filters incl. `year` ranges, `isrc`, `track`
- https://developer.spotify.com/documentation/web-api/concepts/track-relinking — `linked_from` semantics

MusicBrainz (musicbrainz.org; /doc pages are served from the official wiki, content retrieved via wiki.musicbrainz.org with an identifying User-Agent because the doc mirror sits behind a bot challenge):
- https://musicbrainz.org/doc/MusicBrainz_API — base URL `/ws/2/`, entities, `isrc/{isrc}` non-MBID lookup, `fmt=json`
- https://musicbrainz.org/doc/MusicBrainz_API/Rate_Limiting — 1 req/s per IP, 503 on excess, meaningful User-Agent requirement
- https://musicbrainz.org/doc/MusicBrainz_API/Search — recording search fields incl. `firstreleasedate`, `isrc`, `artist`
- Live API verification (2026-08-01): `GET https://musicbrainz.org/ws/2/isrc/GBAYE0601498?fmt=json` → recording "Yellow Submarine", `first-release-date: 1966-08-05`, four ISRCs on one recording; `GET https://musicbrainz.org/ws/2/recording?query=recording:"Come Together" AND artist:"The Beatles"&fmt=json` → scored recording matches
