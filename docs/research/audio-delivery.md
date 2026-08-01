# Research: Audio delivery — how remote players hear the mystery track

**Date:** 2026-08-01
**Question:** Given only the game host authenticates with Spotify Premium (players join from arbitrary browsers, including phones), what are the viable ways for every remote player to hear the mystery track? Spotify removed 30-second preview URLs from its Web API for new apps in Nov 2024.

All claims below are cited to primary sources (official docs, ToS/policy pages, official announcements). Claims that could not be verified against a primary source are flagged inline and collected in the "Unverified claims" section.

---

## TL;DR

- **Spotify's own audio cannot legally power this game at all.** The Spotify Developer Policy flatly prohibits games ("Do not create a game, including trivia quizzes"), one-to-many streaming, and capture/re-streaming. Any option built on Spotify audio (Web Playback SDK capture, re-streaming) is a direct, multi-clause policy violation — and even using the Spotify Web API for metadata in a game carries policy risk the repo owner should weigh.
- **Spotify preview URLs are dead for new apps** (deprecated Nov 27 2024; `preview_url` is documented as Deprecated/nullable, with a note that "Audio Preview Clips may not be offered as a standalone service or product").
- **Best technical+legal fit: Deezer's public API 30-second previews.** Unauthenticated `search` and `track/isrc:{ISRC}` lookups return a `preview` MP3 URL plus `release_date`, and Spotify track metadata includes the ISRC for exact matching. Deezer's developer terms restrict use to non-commercial purposes but contain no game prohibition.
- **iTunes Search API previews are technically easy but contractually poor**: Apple's terms say previews may be used "only to promote store content and not for entertainment purposes" and must not be "used for independent entertainment value" — a music game is squarely entertainment.
- **YouTube embeds fail on spoiler control**: the title/channel avatar cannot be hidden, and hiding, shrinking below 200×200, overlaying, or audio-only playback all violate YouTube's Required Minimum Functionality / Developer Policies.
- **Discord Go Live is a workable manual fallback** (host desktop app shares Spotify audio into the call), but players need the Discord app, audio sharing is desktop-only for the sharer, and streaming Spotify audio to others sits outside anything Spotify or Discord officially sanction.
- **Recommendation (final decision belongs to the repo owner in the "Decide: audio delivery model" ticket):** Deezer previews matched by ISRC as the primary mechanism, with a server-coordinated `<audio>` element per player; Discord voice as the social layer only.

---

## (a) Host-side playback shared over a voice call (Discord Go Live / screen share)

**What Discord officially supports.** Discord's support article [Go Live and Screen Share](https://support.discord.com/hc/en-us/articles/360040816151-Go-Live-and-Screen-Share) documents screen sharing with audio. Per Discord support documentation (surfaced via search; the support pages block automated fetching): audio can be captured by the **Windows desktop app, macOS desktop app (macOS 13+ for app-audio share), Chrome browser (tab share), and mobile clients**; audio sharing is **unavailable on Linux**, and the Discord **web app cannot share system audio** — browser users can only share tab audio via Chrome's picker. macOS audio sharing has a dedicated article: [macOS Screen Share with Audio](https://support.discord.com/hc/en-us/articles/1500006741102-macOS-Screen-Share-with-Audio). I could not verify official audio bitrate figures for Go Live streams — Discord does not document stream audio bitrate on its support pages (unverified).

**Discord's Spotify integration is not a solution.** Discord's [Listening Along with Spotify](https://support.discord.com/hc/en-us/articles/115003966072-Listening-Along-with-Spotify) and Spotify's own [Discord and Spotify](https://support.spotify.com/us/article/discord-and-spotify/) page describe Listen Along, but Spotify states: **"You can't Listen Along when voice chatting"**, and listeners join via their *own* Spotify accounts (free listeners "hear silence when they hear adverts") — and crucially every listener would see the track playing in their own Spotify client, destroying spoiler control. Also unusable mid-voice-call, which is exactly when the game happens.

**ToS position.** Streaming Spotify audio into a Discord call is not covered by any Spotify-sanctioned mechanism. It does not touch the Spotify *developer* platform (no SDA involved), so the Developer Policy technically doesn't apply to the act itself, but Spotify's user-facing guidelines do not authorize retransmission of the service's audio to other people, and Discord's docs never present Go Live as licensed for music redistribution. Risk is realistically low for a private friends call (no enforcement mechanism inside private calls) but it is not an officially sanctioned use. (No primary source affirmatively permits it; absence of permission is the finding.)

**Game-fit notes.** Host must be on the desktop app; if the host shares the Spotify window, the stream's video reveals title/artist — the host must share a different window/blank window. Players watch the stream in Discord clients (desktop app, mobile app, or browser on desktop); phone players effectively need the Discord app installed.

**Scores:** quality 3 · sync 4 · spoiler 3 · phone 2 · ToS 3

## (b) Host browser captures Web Playback SDK audio (getDisplayMedia) and re-streams via WebRTC

**Tab-audio capture is real.** MDN's [getDisplayMedia documentation](https://developer.mozilla.org/en-US/docs/Web/API/MediaDevices/getDisplayMedia) documents the `audio`, `systemAudio`, and `windowAudio` options; audio is opt-in and best-effort ("will contain an audio track, *if audio is supported and available* for the display surface chosen by the user"). The [W3C Screen Capture spec](https://www.w3.org/TR/screen-capture/) makes audio optional ("the user agent is allowed not to return audio even if the audio constraint is present") and forbids audio-only requests ("the user agent MUST reject audio-only requests"). Chrome's extension docs ([Audio recording and screen capture](https://developer.chrome.com/docs/extensions/how-to/web-platform/screen-capture)) show `getDisplayMedia({ audio: true, video: true })` as a supported pattern; Chromium-based browsers offer a preselected "share tab audio" checkbox when a tab is chosen.

**DRM interplay.** Spotify's [Web Playback SDK docs](https://developer.spotify.com/documentation/web-playback-sdk) confirm the SDK uses EME ("The Web Playback SDK require iframes to allow `encrypted-media`") and **requires Premium** ("The Web Playback SDK requires a Spotify Premium subscription"). Playback happens only on the authenticated user's device — the SDK creates a Spotify Connect device in the host's browser; nothing about it delivers audio to other users. The [W3C EME spec](https://www.w3.org/TR/encrypted-media/) contains **no normative requirement** to block screen capture, and the Screen Capture spec says nothing about excluding protected content; capture-blocking (black frames) comes from DRM-vendor robustness rules, which are not public. **Whether Chrome's tab-audio capture actually yields Spotify's decrypted audio could not be verified against any primary source** — treat feasibility as unproven.

**ToS: categorically prohibited.** The [Spotify Developer Policy](https://developer.spotify.com/policy) prohibits, verbatim:
- "**Do not create a game, including trivia quizzes.**" (§III.2 — this bans the entire app category, regardless of audio mechanism)
- "Do not create any product or service which includes any non-interactive internet webcasting service. For example, **you can't create an application which plays content from a single source to several simultaneous listeners.**" (§III.4 — bans exactly this re-streaming architecture)
- "Do not synchronize any sound recordings with any visual media..." (§III.6)

The [Spotify Developer Terms](https://developer.spotify.com/terms) additionally prohibit "facilitating 'stream ripping' or other functionalities that make it easier for users to capture or otherwise make permanent copies of Spotify Content" (§IV.2.b.ii) and license Streaming SDAs only "for private personal use; and on Approved Devices" (§III.1.a). This option is a multi-clause violation using the developer platform directly — the highest-risk option evaluated, with plausible consequences (API key revocation) that would break the whole game, and its core technical premise (capturing EME audio) is unverified anyway.

**Scores:** quality 3 · sync 3 · spoiler 4 · phone 4 · ToS 1

## (c) Per-player YouTube IFrame embeds

**Spoiler control fails on primary-source facts.** YouTube's [player parameters doc](https://developers.google.com/youtube/player_parameters) states: `modestbranding` "is deprecated and will have no effect" (since Aug 15 2023); `showinfo` was deprecated Aug 23 2018 and the video title + channel avatar now "always display before playback begins, when playback is paused, and when playback ends"; related videos can no longer be fully disabled ("you will not be able to disable related videos"). `controls=0` hides controls, but the title overlay at start — which contains the song name — **cannot be hidden by any supported parameter**.

**And the ToS blocks every workaround.** The [Required Minimum Functionality](https://developers.google.com/youtube/terms/required-minimum-functionality) rules require "a viewport that is at least 200px by 200px", prohibit overlays ("You must not display overlays, frames, or other visual elements in front of any part of a YouTube embedded player"), and restrict autoplay ("must not initiate an automatic playback until... more than half of the player is visible"). The [Developer Policies](https://developers.google.com/youtube/terms/developer-policies) prohibit separating audio from video (§III.I.7: "separate, isolate, or modify the audio or video components"), and hidden/background players (§III.I.9: "a player that is not displayed in the page, tab, or screen that the user is viewing"). So: no hiding the player, no shrinking it away, no covering it with a "mystery" card, no audio-only mode. A compliant player necessarily shows the track title.

**Matching quota.** The current [Data API getting-started page](https://developers.google.com/youtube/v3/getting-started) states projects get "a default quota allocation of 100 `search.list` calls, 100 `videos.insert` calls, and 10,000 units per day combined for all other endpoints", and "A search query costs 1 unit" ([quota cost page](https://developers.google.com/youtube/v3/determine_quota_cost)). Note this is **stricter than the older widely-cited model** (search.list = 100 units within 10,000 units/day ≈ 100 searches); the current docs cap search.list at 100 calls/day outright. Either way: ~100 track matches/day without a quota extension — a few game nights, with no headroom.

**Mobile autoplay.** Chrome's [autoplay policy](https://developer.chrome.com/blog/autoplay): "Muted autoplay is always allowed"; sound requires that "the user has interacted with the domain (click, tap, etc.)" (the Media Engagement Index path is "desktop only"). iOS Safari ([WebKit blog](https://webkit.org/blog/6784/new-video-policies-for-ios/)): muted/silent video may autoplay, but "If a `<video>` element gains an audio track or becomes un-muted without a user gesture, playback will pause." Workable — one tap per round unmutes — but combined with the spoiler problem it's moot.

**Scores:** quality 4 · sync 2 · spoiler 1 · phone 3 · ToS 2

## (d) Surviving 30-second preview APIs (Deezer, iTunes) — and Spotify's status

**Spotify previews are gone for new apps.** The official announcement [Changes to the Web API (Nov 27 2024)](https://developer.spotify.com/blog/2024-11-27-changes-to-the-web-api) removed several capabilities — including 30-second preview URLs — for "new applications" and existing apps still in development mode. The current [Get Track reference](https://developer.spotify.com/documentation/web-api/reference/get-track) marks `preview_url` as **Deprecated** and nullable ("A link to a 30 second preview (MP3 format) of the track. Can be `null`") with the policy note "Audio Preview Clips may not be offered as a standalone service or product." A new app registered in 2026 should expect `preview_url` to be null.

**Deezer: verified working, unauthenticated.** Live queries against the public API (the API itself as primary source):
- [`https://api.deezer.com/search?q=artist:"queen" track:"bohemian rhapsody"`](https://api.deezer.com/search) returned track JSON **without any authentication**, each track carrying a `preview` field with a ~30s MP3 CDN URL (time-limited `hdnea`/`hmac` signed), plus `title`, `artist.name`, `album.title`, `duration`, and `isrc`.
- [`https://api.deezer.com/track/isrc:GBUM71029604`](https://api.deezer.com/track/isrc:GBUM71029604) returned a valid track by **ISRC lookup**, including `preview` and **`release_date`** — and Spotify's [Get Track](https://developer.spotify.com/documentation/web-api/reference/get-track) response includes `external_ids.isrc`, so exact cross-catalog matching from Spotify metadata is straightforward (fallback: artist+title search).

Deezer's [developer Terms of Use](https://developers.deezer.com/termsofuse) limit use "for a non-commercial purpose and in a non-commercial environment" (the developer "shall not perceive, receive, generate... any moneys"), and contain **no prohibition on games**. Caveats: the developer portal is login-gated/poorly maintained (documentation pages did not render for anonymous fetches), the terms text appears dated (references "Premium+" accounts), and preview bitrate is not officially documented (unverified). A friends-and-family free game fits the non-commercial restriction.

**iTunes Search API: technically fine, contractually wrong.** The [official docs](https://developer.apple.com/library/archive/documentation/AudioVideo/Conceptual/iTuneSearchAPI/index.html) offer unauthenticated search returning song previews, rate-limited to "approximately 20 calls per minute (subject to change)" ([Searching page](https://developer.apple.com/library/archive/documentation/AudioVideo/Conceptual/iTuneSearchAPI/Searching.html)). But the same overview page's terms state previews may be used "**only to promote store content and not for entertainment purposes**", must be "streamed only, and not downloaded, saved, cached, or synchronized with video", must carry "provided courtesy of iTunes" attribution, and must not be "used for independent entertainment value apart from its promotional purpose." A guessing game is independent entertainment value — this is a direct terms conflict, so iTunes belongs at most as a last-resort fallback, knowingly off-terms. (The commonly repeated "often 90 seconds" preview length appears nowhere in the official docs — unverified.)

**Game-fit.** Previews are plain MP3 URLs, so each player's browser plays them in an ordinary `<audio>` element: full app control over UI (zero spoilers), server-coordinated start timestamps for rough sync, one user tap per session satisfies mobile autoplay gesture rules ([Chrome](https://developer.chrome.com/blog/autoplay), [WebKit](https://webkit.org/blog/6784/new-video-policies-for-ios/)). 30 seconds per track is well-suited to a Hitster round.

**Scores (Deezer path):** quality 3 · sync 4 · spoiler 5 · phone 5 · ToS 3
**Scores (iTunes path):** quality 3 · sync 4 · spoiler 5 · phone 5 · ToS 2

## (e) Other credible options

- **Spotify Connect / host-device playback only.** The Web API player endpoints and [Web Playback SDK](https://developer.spotify.com/documentation/web-playback-sdk) let the host's authenticated session control playback on the host's own device; audio never reaches other players. Only useful for a same-room game or combined with option (a)'s call sharing. Note the game prohibition in [Developer Policy §III.2](https://developer.spotify.com/policy) still hangs over any Spotify-platform usage, including metadata-only use in this game.
- **Apple Music MusicKit.** [developer.apple.com/musickit](https://developer.apple.com/musickit/) confirms web playback exists and requires signed developer tokens via "Certificates, Identifiers & Profiles" (i.e., a paid Apple Developer Program membership in practice). **I could not verify from a primary source that MusicKit plays preview clips for users who are not signed-in Apple Music subscribers** (the MusicKit docs site is JS-rendered and did not yield the claim); and Apple's preview terms concerns from (d) likely carry over. Not recommended without further verification.
- **SoundCloud API.** [developers.soundcloud.com](https://developers.soundcloud.com/) currently shows an open "Get an API key" registration and an API to "upload, play, and engage with content". Catalog is creator-uploaded; mainstream chart tracks across decades (the core Hitster need) are not reliably present. Viable only as a curiosity.
- **Host-supplied audio files.** The host uploads/owns clips; the app streams them to players over plain HTTP/WebRTC. No platform ToS involved — copyright compliance shifts entirely to the host (no primary source applies; this is a licensing question, not an API question). Maximum control, maximum manual effort.

---

## Comparison table

Scores 1–5, 5 = best (for ToS/legal risk, 5 = lowest risk).

| Option | Audio quality | Sync feasibility | Spoiler control | Phone reliability | ToS/legal risk |
|---|---|---|---|---|---|
| (a) Discord Go Live share of host Spotify | 3 | 4 | 3 | 2 | 3 |
| (b) Tab-capture Web Playback SDK → WebRTC | 3 | 3 | 4 | 4 | 1 |
| (c) Per-player YouTube IFrame embeds | 4 | 2 | 1 | 3 | 2 |
| (d) Deezer 30s previews (ISRC-matched) | 3 | 4 | 5 | 5 | 3 |
| (d′) iTunes Search API previews | 3 | 4 | 5 | 5 | 2 |
| (e) Host-supplied audio files | 5 | 4 | 5 | 5 | 3 |

## Recommendation

**Recommended: option (d), Deezer 30-second previews as the primary audio path**, matched from Spotify track metadata by ISRC (`external_ids.isrc` → `api.deezer.com/track/isrc:{isrc}`, artist+title search as fallback), delivered to each player as a plain `<audio>` element with server-coordinated start times and a one-tap unlock to satisfy mobile autoplay gesture rules. Keep **Discord voice (option a)** purely as the social/voice layer, and optionally as a documented manual fallback when a track has no Deezer preview. Rule out (b) entirely (multi-clause Spotify Developer Policy violation with unproven technical feasibility) and (c) (spoiler control is impossible within YouTube's Required Minimum Functionality).

Two risks the repo owner must explicitly accept or mitigate:
1. **Spotify Developer Policy §III.2 bans games/trivia quizzes outright** — this affects even the metadata/host-auth side of the project, independent of audio delivery.
2. **Deezer's developer terms are non-commercial-only and the portal is poorly maintained** — previews work unauthenticated today, but there is no strong stability guarantee.

**The final choice belongs to the repo owner** and should be made in the **"Decide: audio delivery model"** ticket; this document is input, not a decision.

## Unverified claims (no primary source found)

- Whether Chrome tab-audio capture actually yields decrypted audio from Spotify's EME-protected Web Playback SDK stream (DRM robustness rules are not public).
- Discord Go Live audio bitrate/quality limits (not documented on official support pages).
- Whether phone players can watch a Go Live stream in a mobile *browser* rather than the Discord app.
- Deezer preview bitrate, preview coverage breadth, and long-term API stability; the Deezer developer terms text appears dated.
- iTunes previews being "often 90 seconds" (official docs only say "previews").
- MusicKit playing previews for non-signed-in users (docs site not fetchable; claim not confirmed).
- Discord support-page statements were sourced via search snippets of support.discord.com because the pages return HTTP 403 to automated fetchers; wording is paraphrased from those snippets rather than quoted from a fetched page.
