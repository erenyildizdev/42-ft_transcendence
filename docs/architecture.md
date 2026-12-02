# System architecture and game engine

[Back to README](../README.md)

## Application boundaries

The browser runs a TypeScript single-page application built with Vite and styled with Tailwind CSS and project stylesheets. Nginx terminates HTTPS and routes same-origin traffic to Vite or Fastify. Fastify serves JSON routes and uploaded files, and Socket.IO attaches to the same HTTP server. HTTP and socket handlers share Prisma Client and SQLite. The browser draws Pong using Canvas 2D. Local play runs in the browser and remote play advances on the server.

```mermaid
flowchart LR
    Browser["Browser · TypeScript SPA and Canvas"]
    Proxy["Nginx · HTTPS on host port 4043"]
    Vite["Vite · UI and HMR"]
    subgraph Backend["Node.js process"]
        Routes["Fastify · authentication, users, tournaments"]
        Auth["JWT pre-handler · protected API routes"]
        Socket["Socket.IO · chat, presence, games"]
        State["Live queues, rooms and simulation state"]
        Prisma["Shared Prisma Client"]
        Routes -->|Protected requests| Auth
        Auth --> Prisma
        Routes -->|Handlers and login| Prisma
        Routes --> Socket
        Socket --> State
        Socket --> Prisma
    end
    Browser <-->|HTTPS and Socket.IO| Proxy
    Proxy <-->|UI and HMR| Vite
    Proxy <-->|API and uploads| Routes
    Proxy <-->|Socket.IO upgrade| Socket
    Prisma --> SQLite[("SQLite")]
    Routes --> Uploads[("Avatar files")]
    subgraph Observability["Infrastructure monitoring"]
        Exporter["Node Exporter"]
        Prom["Prometheus"]
        Grafana["Grafana"]
        Exporter -.->|Configured scrape| Prom
        Grafana -.->|Configured datasource| Prom
    end
```

[Frontend entry](../frontend/src/main.ts) · [Backend entry](../backend/server.js) · [Socket integration](../backend/websockets/index.js) · [Nginx configuration](../nginx/)

## Frontend navigation

The router resolves an exact page or a parameterized path. It intercepts links marked `data-link`, supports browser history through `popstate`, and calls page render, post-render and cleanup hooks. Protected pages require a browser access token. The token is shared by the request wrapper and socket handshake. UI state is split among page instances, chat memory, and browser storage for the session, language and game settings. Translation catalogs are provided for English, Turkish and Russian. The presence of catalogs and responsive controls does not establish complete localization or accessibility conformance.

```mermaid
flowchart TD
    Login["/ · sign in"] --> Register["/register"]
    Login --> Dashboard["/dashboard · social and chat"]
    Dashboard --> Lobby["/lobby"]
    Dashboard --> Profile["/profile/:id"]
    Profile --> History["/profile/:id/history"]
    Profile --> Edit["/profile/edit · own account"]
    Lobby --> Settings["/game-settings"]
    Lobby --> Local["/local-game"]
    Lobby --> Queue["/online-lobby"]
    Queue --> Online["/online-game"]
    Lobby --> List["/tournaments"]
    List --> Detail["/tournaments/:id"]
    Detail --> TSettings["/game-settings/tournament/:id"]
    Detail --> Play["/tournament/:id/play"]
    Play --> Online
```

The diagram groups related views along the usual workflow. The router also resolves protected URLs directly. The monitoring services have their own data path, documented separately. [Router](../frontend/src/router/index.ts) · [Pages](../frontend/src/pages/) · [Frontend source](../frontend/src/) · [Observability](deployment.md#observability-data-flow)

## Backend responsibilities and data ownership

Fastify registers CORS, multipart upload handling and static avatar serving. Its route modules own registration and login, authenticated account and social operations, and tournament administration. Middleware verifies JWTs, while handlers decide whether the resolved account can act on a specific resource. Several endpoints perform field checks directly in the handler. See the [HTTP reference](api-reference.md) for route-level behavior.

Socket.IO maintains a user-to-socket map and room membership. Public chat resolves recipient blocking rules server-side. Private messages resolve the recipient via the user map and check blocks before delivery. Chat display history is held by the browser during a session. The backend keeps matchmaking queues, live games, tournament pairs, countdowns and readiness in process memory. SQLite holds users, relationships, match results and tournament membership. A process restart clears live state. Uploaded avatars are separate filesystem objects.

The dashboard refreshes friendship data after socket notifications and displays invitation prompts using shared modal controls. These notifications are transient. Profile views refer to a default-avatar path that has no corresponding public file in the current tree. [Dashboard](../frontend/src/pages/DashboardPage.ts) · [Notification helper](../frontend/src/utils/notifications.ts) · [Static frontend assets](../frontend/public/)

| State | Owner | Lifetime |
| --- | --- | --- |
| Session token, locale, game preferences | Browser local storage | Across reloads until cleared or replaced. HTTP token validity expires independently. |
| Chat display and route state | Browser memory | Current app session |
| Connected users, queues, live games and readiness | Backend memory and Socket.IO rooms | Current connection or backend process |
| Accounts, friends, blocks, matches and tournaments | SQLite through Prisma | Database lifetime |
| Avatar bytes | Backend upload directory | Storage lifetime |

[REST handlers](../backend/api/) · [Socket handlers](../backend/websockets/) · [Persistence](database.md)

## Game engine

### Local play

The local page uses one 800 × 600 world, two 10 × 100 paddles and a ball of radius 10. Each browser animation-frame callback runs one update and paint. The update advances the ball by its velocity times the active speed multiplier, reflects vertical velocity at the top and bottom, and tests the ball bounds against the paddles. Motion is stepped per frame, so the browser's frame rate affects progress. A breach at the left or right side increments the opposing score and resets the ball centrally with a randomized direction. Local play keeps scoring until the players leave the view.

The paddle hit uses normalized offset `q = (ballY − paddleCenterY) / 50` and `angle = q × π / 4`. For speed magnitude `s` and `q = 0.5`, the angle is `π / 8` and the new vertical component is `1.5 × s × sin(π / 8) ≈ 0.574 × s`. The horizontal component points away from the struck paddle with magnitude `1.05 × s`. A position correction moves the ball out of the paddle's collision boundary. [Local simulation and controls](../frontend/src/pages/LocalGamePage.ts)

### Remote play

The server loop advances at a nominal 60 updates per second. In the default 800 × 800 world the paddles are 15 pixels thick and 100 long. The ball starts at the center with increments `(8, 6)` per nominal tick. Paddles receive axis-specific movement and clamp to the board. The ball advances once per tick and reflects its normal velocity component when moving towards a paddle and its center falls within that paddle's span. A left/right crossing scores against the side that was breached. In 1v1 the top and bottom reflect the ball. In 2v2 those edges can also be breached, and a vertical result takes precedence if both axes cross in the same update. The server ends a match at 20 points or on forfeit and attempts to save its outcome.

The browser sends movement at a nominal 60 Hz and renders the latest received snapshot in its animation loop. Snapshot fields cover ball, paddles, scores, and enabled power-ups. The SpeedBoost effect multiplies motion by 1.5 for five seconds when the ball overlaps its pickup area. Local spawning uses an eight-second interval and online spawning uses a 15-second interval. These are code-level timings. Actual cadence depends on the event loop, browser and network. Collision detection is discrete, and the client renders without prediction or snapshot interpolation.

```mermaid
stateDiagram-v2
    [*] --> Simulating: Start match
    Simulating --> Simulating: Step, collide and emit snapshot
    Simulating --> ResetBall: Ball exits before winning score
    ResetBall --> Simulating: Center ball and continue
    Simulating --> Finished: Winning score or forfeit
    Finished --> [*]: Persist outcome and stop simulation
```

The lifecycle labels represent code paths rather than stored states. On a normal score finish the loop stops and player sockets leave the room, but the `gameRooms` map retains its entry. Forfeit cleanup removes the map entry. It sends `gameOver` to remaining players before the persistence calls. The ordinary match start event reports the queue mode. The game record overlays game settings on its mode field, so a gameplay theme can replace that field in saved matches or replayed start metadata.

[Online simulation](../backend/websockets/gameHandler.js) · [Online view](../frontend/src/pages/OnlineGamePage.ts) · [Socket events](realtime-protocol.md)

## Algorithmic cost

| Operation | Bound from the implementation |
| --- | --- |
| Local game step | Constant simulation cost with a fixed number of paddles and a bounded pickup set. Canvas paint depends on display and drawing work. |
| Online game step | Linear in paddles, pickups and active effects checked by that tick. Each recipient also incurs snapshot delivery and serialization overhead. Current games use two or four paddles. |
| Queue insertion or removal | Linear scan in the number queued. Match formation takes the first two or four eligible entries and shuffles the four-player group with Fisher–Yates. |
| Tournament round selection | Linear work in the active roster returned by the database for one shuffle and next-pair selection. Across repeated elimination rounds this can sum to quadratic roster work if each successful match removes one player. Database and network costs are separate. |
| Public chat delivery | Linear in connected recipients with sequential block checks. Private chat uses an expected constant-time map lookup plus a database check and at most two deliveries. |

The bounds describe work in the source. They do not measure throughput, latency or scalability. [Game handler](../backend/websockets/gameHandler.js) · [Tournament handler](../backend/websockets/tournamentHandler.js) · [Chat handler](../backend/websockets/chatHandler.js)
