# Research: real-time stack for a TypeScript turn-based party game on Coolify

Resolves [#2](https://github.com/EuanMorgan/music-game/issues/2). Researched 2026-08-01 against primary sources (official docs, GitHub/npm registry data, maintainer statements). Context: authoritative game server for a Hitster-style turn-based party game, ~2-10 players per room, ephemeral rooms with join codes, phone/laptop browsers over the internet, self-hosted as a Docker container on the owner's Coolify instance behind its reverse proxy, single node.

**Recommendation: Colyseus. Runner-up: Socket.IO.** The choice itself belongs to the owner (made in the "Decide: real-time stack" ticket, #6).

## Comparison at a glance

| | Room/state model | Reconnect & presence | TS DX / message safety | Maturity & maintenance | Coolify deploy |
|---|---|---|---|---|---|
| **Colyseus** | Purpose-built: Room lifecycle, delta-synced schema state, join-by-code | First-class (`allowReconnection`, buffered messages, session restore) | Good; schema typed end-to-end, message typing manual + Zod in 0.17 | Active (releases monthly+), but 0.x churn, ~1 lead maintainer, 32k weekly dl | Plain Node container; no Redis/sticky needed single-node |
| **Socket.IO** | Rooms = broadcast channels only; game state hand-rolled | Auto-reconnect + connection state recovery (v4.6+) | Typed event generics; no runtime validation, no state sync | Extremely mature; 15.7M weekly dl; slow core cadence, ~1 maintainer | Trivial; polling fallback helps flaky phone networks |
| **plain ws** | Nothing; hand-roll rooms, protocol, everything | Nothing; hand-roll heartbeat + reconnect + resync | None; hand-roll Zod protocol + shared types | Rock solid; ~246M weekly dl | Trivial |
| **tRPC v11 subscriptions** | No room concept; hand-roll event bus keyed by room | SSE auto-reconnect + `tracked()` event replay built in | Best-in-class: end-to-end inference, Zod inputs | Active, v11 GA Mar 2025, 4.7M weekly dl | Trivial (SSE = plain HTTP) |
| **PartyKit / partyserver** | Excellent model (server class per room) | Good (partysocket client) | Good | partykit classic dormant; partyserver active | **Not viable — Cloudflare-only, no Docker path** |

## Per-option findings

### Colyseus — recommended

Close to purpose-built for this exact game shape.

- **Rooms & join codes**: Room lifecycle hooks (`onCreate`/`onAuth`/`onJoin`/`onLeave`/`onDispose`; 0.17 adds `onDrop`/`onReconnect`), `maxClients` auto-locks when full, rooms auto-dispose when empty (`autoDispose: true` default) — exactly the ephemeral-room model. `roomId` is customisable in `onCreate()`; the docs have an official recipe for short join codes with uniqueness guaranteed via the Presence registry, and clients join with `joinById()` even for private rooms. ([room](https://docs.colyseus.io/room), [custom-room-id recipe](https://docs.colyseus.io/recipes/custom-room-id), [matchmaker](https://docs.colyseus.io/matchmaker))
- **State sync**: server-authoritative by design — "only the server can directly mutate the state". `@colyseus/schema` sends binary delta patches on a configurable `patchRate` (default 50ms). Clients get typed state callbacks without codegen (TS client imports the server schema classes). Limits: 64 fields per Schema, decorator config required. ([state](https://docs.colyseus.io/state), [schema](https://docs.colyseus.io/state/schema), [state-sync-callbacks](https://docs.colyseus.io/sdk/state-sync-callbacks))
- **Reconnect**: `allowReconnection(client, seconds)` (or `"manual"` for indefinite); on rejoin the client keeps its `sessionId`/`auth`/`userData` and messages sent while disconnected are buffered and delivered in order. Resumes via a `reconnectionToken`. This is the strongest reconnect story of any option — critical for phones locking screens mid-game. ([reconnection](https://docs.colyseus.io/room/reconnection))
- **TS DX**: schema is typed end-to-end; message payload typing is manual via generics you declare, with Zod runtime validation of messages added in 0.17 (`messages = { chat: validate(z.object({...}), handler) }`). No automatic cross-wire inference a la tRPC. ([messages](https://docs.colyseus.io/room/messages), [0.17 migration](https://docs.colyseus.io/migrating/0.17))
- **Maturity**: current 0.17 (`@colyseus/core@0.17.46` released 2026-07-30; steady multiple-per-month cadence); ~7.1k stars, 23 open issues; ~32.6k weekly npm downloads. **Risks**: pre-1.0 with real breaking changes each minor (0.15→0.16→0.17 each have migration guides), and a bus factor concentrated in one lead maintainer (Endel Dreyer), funded via Colyseus Cloud. Pin a minor and migrate deliberately. ([releases](https://github.com/colyseus/colyseus/releases), [repo](https://github.com/colyseus/colyseus))
- **Deploy**: "Deploying Colyseus is no different than deploying a regular Node.js application." Official docs cover Dockerfile, reverse-proxy websocket headers, and TLS. Single node needs **no Redis and no sticky sessions** (`LocalPresence` default); the multi-node path (Redis presence/driver, room-per-process routing) exists if ever needed. Graceful shutdown on SIGTERM is built in — plays well with Coolify's container stop semantics; add a one-liner `/health` HTTP route for Coolify health checks. ([deployment](https://docs.colyseus.io/deployment), [scalability](https://docs.colyseus.io/scalability), [graceful-shutdown](https://docs.colyseus.io/server/graceful-shutdown))

### Socket.IO — runner-up

The battle-tested transport; you build the game layer yourself.

- **Rooms**: "an arbitrary channel that sockets can join and leave" — a broadcast routing mechanism only, no application state. Game state (turn order, phase, scores, timeline) is fully hand-rolled and pushed via your own events. ([rooms](https://socket.io/docs/v4/rooms/))
- **Reconnect**: client auto-reconnects by default (exponential backoff). **Connection state recovery** (v4.6.0, 2023) restores socket id, rooms, and `data` within a `maxDisconnectionDuration` window and resends missed packets — but docs warn recovery "will not always be successful", so you still design a full-state resync message for `socket.recovered === false`. Heartbeat defaults detect a dead peer in up to ~45s; tune down for party-game UX. ([connection-state-recovery](https://socket.io/docs/v4/connection-state-recovery), [client-options](https://socket.io/docs/v4/client-options/), [server-options](https://socket.io/docs/v4/server-options/))
- **TS DX**: `ServerToClientEvents`/`ClientToServerEvents` generics type emits/handlers including acks; docs explicitly note this is not runtime validation — pair with Zod. ([typescript](https://socket.io/docs/v4/typescript/))
- **Delivery semantics**: message ordering guaranteed; delivery is "at most once" by default — design idempotent events / resync accordingly. ([delivery-guarantees](https://socket.io/docs/v4/delivery-guarantees/))
- **Maturity**: 4.8.3 (Mar 2026), ~63k stars, ~15.7M weekly downloads; underlying engine.io packages patched steadily through 2026. Stable/slow-moving; effectively one active maintainer (darrachequesne). ([releases](https://github.com/socketio/socket.io/releases), [npm](https://registry.npmjs.org/socket.io/latest))
- **Deploy**: long-polling fallback + websocket upgrade is a real plus on flaky phone networks/hostile proxies. Sticky sessions only matter multi-node with polling — irrelevant single-node. Proxy needs only standard websocket upgrade passthrough. ([reverse-proxy](https://socket.io/docs/v4/reverse-proxy/), [multiple-nodes](https://socket.io/docs/v4/using-multiple-nodes/))

### plain `ws` + custom protocol

- Maximally mature transport (8.21.1, Jul 2026; ~246M weekly downloads; maintainers still patch four major lines). ([repo](https://github.com/websockets/ws))
- Provides nothing above the socket: no rooms, no reconnect (browser `WebSocket` has none), no heartbeat by default (README FAQ gives the canonical ping/pong pattern), no message schema, no fallback transport. You own four nontrivial subsystems: rooms, heartbeat, reconnection + state-resync protocol, and a Zod-typed shared message schema. The reconnect/resync protocol is the hidden cost — phones drop constantly. Leave permessage-deflate off (README warns of "catastrophic memory fragmentation" under concurrency). ([README](https://github.com/websockets/ws))
- Verdict: viable and dependency-light, but you'd be re-implementing the worst 30% of Colyseus by hand for no gain at this scale.

### tRPC v11 subscriptions

- Model: subscriptions are server→client streams (async generators); player actions are ordinary Zod-validated mutations. tRPC's own docs recommend SSE (`httpSubscriptionLink`) over `wsLink`: "we recommend using SSE for subscriptions as it's easier to setup". ([subscriptions](https://trpc.io/docs/server/subscriptions))
- **Reconnect is surprisingly good**: SSE auto-retries via `EventSource`, and the `tracked()` helper gives automatic resume-from-`lastEventId` event replay — the phone-lock/rejoin case handled for free. `wsLink` has configurable backoff + opt-in keepalive. ([httpSubscriptionLink](https://trpc.io/docs/client/links/httpSubscriptionLink), [wsLink](https://trpc.io/docs/client/links/wsLink))
- **Best type-safety of any option**: full end-to-end inference without codegen, runtime-validated inputs, v11 output validators on subscription streams.
- Costs: no room concept (hand-roll a per-room event bus that mutations publish to and generators consume), presence/disconnect detection is indirect in SSE mode (generator teardown, not a socket close event), and client wiring needs `splitLink`. Fine at turn-based cadence; wrong for anything twitchy. ([v11 announcement](https://trpc.io/blog/announcing-trpc-v11))
- Verdict: credible dark horse, strongest if the app ends up tRPC-heavy anyway — but the game layer (rooms, presence) is as hand-rolled as plain ws.

### PartyKit / partyserver — ruled out for this deployment

- **partyserver** (now at [github.com/cloudflare/partykit](https://github.com/cloudflare/partykit), actively released) is literally a class extending Cloudflare `DurableObject` — it runs only on Cloudflare Workers. No Node adapter, no Docker path exists or is planned.
- **PartyKit classic** never shipped self-hosting: the only "own infrastructure" option is deploying to *your own Cloudflare account* ([deploy-to-cloudflare](https://docs.partykit.io/guides/deploy-to-cloudflare/)); maintainer confirmed in [partykit#551](https://github.com/partykit/partykit/issues/551) that true self-hosting was roadmap-only, and it died with the April 2024 Cloudflare acquisition. Classic is dormant (last npm release May 2025).
- Ruled out on hosting model, not API quality — the server-class-per-room pattern is exactly right and is what Colyseus (or a hand-rolled `Map<joinCode, Room>`) gives you on your own box. Cloudflare's **partysocket** client (auto-reconnect, buffering) is runtime-agnostic and could be reused against any WebSocket server.

## Coolify deployment (applies to all viable options)

- Coolify's proxies are **Traefik (default)** or Caddy (experimental). Both proxy WebSockets automatically with zero special config — Traefik: "supports WebSocket (WS) and WebSocket Secure (WSS) connections out of the box". ([Coolify proxies](https://coolify.io/docs/knowledge-base/server/proxies), [Traefik](https://doc.traefik.io/traefik/expose/overview/), [Caddy](https://caddyserver.com/docs/caddyfile/directives/reverse_proxy))
- **TLS/wss:// is free**: enter the domain with `https://` and Coolify auto-provisions/renews Let's Encrypt certs; TLS terminates at Traefik, `wss://` just works. ([domains](https://coolify.io/docs/knowledge-base/domains))
- Gotchas: set **Ports Exposes** to the app's listen port (the #1 cause of 502s), bind the server to `0.0.0.0` not localhost, and make health checks pass (failing checks → Traefik drops the route; image needs curl/wget, or disable checks). No websocket-specific labels exist or are needed. ([applications](https://coolify.io/docs/applications), [bad-gateway](https://coolify.io/docs/troubleshoot/applications/bad-gateway), [no-available-server](https://coolify.io/docs/troubleshoot/applications/no-available-server))
- **Scaling**: Coolify has no native same-node replicas for one app anyway, so the single-container/single-node plan sidesteps sticky sessions entirely; real scaling later = multiple servers behind an external LB, or Colyseus's own multi-process model. ([scalability](https://coolify.io/docs/knowledge-base/internal/scalability))

## Recommendation (owner decides in ticket #6)

**Primary: Colyseus.** It is the only option whose core abstractions — authoritative rooms with lifecycle, delta-synced state, join-by-code, buffered-message reconnection — are precisely this game's requirements, and its self-host story is a plain Node container with no extra infrastructure on a single node. The costs (0.x breaking changes per minor, single-lead bus factor, ~32k weekly downloads vs Socket.IO's millions) are real but manageable for a personal project: pin the minor version and migrate deliberately.

**Runner-up: Socket.IO.** Choose it instead if minimizing framework risk matters more than the game-layer features: it is vastly more battle-tested and its polling fallback is the most robust transport for hostile mobile networks — but you then hand-roll room state, turn logic sync, and reconciliation that Colyseus provides, and its connection-state recovery is best-effort where Colyseus's reconnection is designed-in.

Worth keeping in mind: **tRPC v11 SSE subscriptions** if the rest of the app standardizes on tRPC (best type-safety, free event replay); **plain ws** only if a zero-framework core becomes a goal. **PartyKit/partyserver** is off the table while Coolify self-hosting is a hard requirement.

## Sources

Consolidated primary sources (all verified 2026-08-01):

- Colyseus: [docs.colyseus.io](https://docs.colyseus.io/room) (room, reconnection, messages, state, schema, matchmaker, presence, deployment, scalability, graceful-shutdown, custom-room-id recipe, 0.17 migration), [github.com/colyseus/colyseus](https://github.com/colyseus/colyseus) + releases, npm downloads API
- Socket.IO: [socket.io/docs/v4](https://socket.io/docs/v4/rooms/) (rooms, connection-state-recovery, typescript, client/server options, how-it-works, reverse-proxy, using-multiple-nodes, delivery-guarantees, changelogs 4.6.0/4.7.0), [github.com/socketio/socket.io](https://github.com/socketio/socket.io), npm registry/downloads API
- ws: [github.com/websockets/ws](https://github.com/websockets/ws) README (FAQ, permessage-deflate warning), npm registry/downloads API
- tRPC: [trpc.io/docs/server/subscriptions](https://trpc.io/docs/server/subscriptions), [server/websockets](https://trpc.io/docs/server/websockets), [client/links/httpSubscriptionLink](https://trpc.io/docs/client/links/httpSubscriptionLink), [client/links/wsLink](https://trpc.io/docs/client/links/wsLink), [v11 announcement](https://trpc.io/blog/announcing-trpc-v11), [github.com/trpc/trpc](https://github.com/trpc/trpc)
- PartyKit/partyserver: [docs.partykit.io](https://docs.partykit.io/guides/deploying-your-partykit-server/) (deployment, deploy-to-cloudflare, how-partykit-works, partyserver-api), [github.com/partykit/partykit issue #551](https://github.com/partykit/partykit/issues/551), [github.com/cloudflare/partykit](https://github.com/cloudflare/partykit), [Cloudflare acquisition post](https://blog.cloudflare.com/cloudflare-acquires-partykit), npm registry/downloads API
- Coolify: [coolify.io/docs](https://coolify.io/docs/knowledge-base/server/proxies) (proxies, domains, applications, builds/packs, environment-variables, troubleshooting bad-gateway/no-available-server, scalability), [github.com/coollabsio/coolify issue #4002](https://github.com/coollabsio/coolify/issues/4002), discussions #3862/#2454
- Proxies: [Traefik websocket support](https://doc.traefik.io/traefik/expose/overview/), [Traefik sticky sessions](https://doc.traefik.io/traefik/reference/routing-configuration/http/load-balancing/service/), [Caddy reverse_proxy](https://caddyserver.com/docs/caddyfile/directives/reverse_proxy)
