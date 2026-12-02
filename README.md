*This project has been created as part of the 42 curriculum by eryildiz, hdemirel.*

# ft_transcendence

## Description

ft_transcendence is the final collaborative project of the 42 School Common Core. This implementation is a browser-based Pong application with shared-device play, real-time 1v1 and 2v2 matches, tournaments, and an account and social layer. It combines a TypeScript frontend with a Node.js backend, a relational database and a containerized development stack.

The team implemented both a local game loop and a server-driven multiplayer loop. The latter accepts player input over Socket.IO, advances the simulation and publishes snapshots for the browser to draw. HTTP routes handle accounts, relationships and tournament administration.

## Application overview

This diagram is derived from the checked-in implementation. A live browser capture was unavailable during this review.

```mermaid
flowchart LR
    Browser["Browser · views and Canvas"]
    Nginx["Nginx · HTTPS"]
    UI["Vite · TypeScript SPA"]
    API["Fastify · HTTP and Socket.IO"]
    Game["Server · queues and game loop"]
    DB[("SQLite · Prisma")]
    Browser <-->|HTTPS| Nginx
    Nginx -->|Pages and HMR| UI
    Nginx -->|HTTP routes and socket upgrades| API
    API <--> Game
    API --> DB
```

| Area | Behavior present in source |
| --- | --- |
| Local Pong | Two players share one canvas, with keyboard and touch input, a score display and configurable game options. |
| Online Pong | FIFO matchmaking pools for two or four sockets, server-side collisions and scoring, game snapshots, and saved results. Direct invitations start 1v1 games. |
| Tournaments | Create and join a four-to-eight-player tournament. The server repeatedly selects a pair, collects readiness, starts a countdown and records elimination and the winner. Fresh migrations omit a settings field used by this path. |
| Accounts and social | Register and sign in, edit an account or avatar, maintain friendships and blocks, and chat with connected users. |
| Match history | Persists game rows and updates user counters. The current profile query selects matches through the first two player positions. |
| Presentation | Responsive views, Canvas rendering, and English, Turkish and Russian catalogs. Translation and accessibility coverage has not been measured. |
| Operations | Nginx HTTPS, Compose services and monitoring configuration. The exporter target and Grafana datasource require listener checks. |

## Technical stack

Versions are declared in the manifests. The tree contains no npm lockfiles.

| Layer | Technologies |
| --- | --- |
| Browser | TypeScript ~5.8.3, Vite ^7.1.2, Canvas 2D, Tailwind CSS ^3.4.17, PostCSS ^8.5.6, Autoprefixer ^10.4.21 |
| HTTP service | Node 20 in the container images, Fastify ^5.6.0, Fastify CORS, multipart and static plugins, dotenv ^17.2.2 |
| Real-time | Socket.IO server and client ^4.8.1 |
| Authentication | bcrypt ^6.0.0 and jsonwebtoken ^9.0.2 |
| Storage | Prisma and Prisma Client ^6.15.0 with SQLite |
| Deployment and monitoring | Docker Compose, Nginx, Prometheus, Grafana and Node Exporter |
| Development tooling | TypeScript compiler, Vite, nodemon, ESLint and Prettier |

The custom SPA router keeps browser navigation and view lifecycle in TypeScript. Socket.IO room broadcasts address active game and tournament participants. SQLite keeps persisted data in a file and Prisma expresses the six-table relational schema and its migrations. Compose describes the proxy, application services and monitoring on a common network. [Frontend manifest](frontend/package.json) · [Backend manifest](backend/package.json) · [Compose](docker-compose.yml)

## Frontend, backend and persistence

The frontend router dispatches static and parameterized pages, runs their rendering hooks and manages history. The browser uses a shared API wrapper for authenticated HTTP requests and a socket client for live updates. Fastify registers 27 HTTP handlers, including its internal root check. Authentication issues a one-hour JWT after verifying a bcrypt hash with cost 10. The browser stores the token in local storage and sends a bearer header for protected requests and an auth payload for the socket handshake. Authorization is enforced in the relevant HTTP handlers. HTTP token expiry and the lifetime of an established socket are separate.

Prisma defines six models. `User` connects to `Friendship` and `Block` through directional relations, to `Match` through up to four player positions, and to `Tournament` as creator or winner. `TournamentPlayer` is a unique user–tournament membership with elimination state. SQLite persists these records. Active matches, queues and readiness are held in process memory. Avatar bytes are written to the backend filesystem, and the database can hold their URL.

The current migration chain omits `Tournament.gameSettingsJson` and the unique index on `User.name`, both expected by the Prisma schema and routes. The schema diagram, constraints, migration sequence and query boundaries are in the [database guide](docs/database.md). [HTTP contracts](docs/api-reference.md) · [Navigation and boundaries](docs/architecture.md)

## Real-time gameplay

The server has 15 inbound handlers including disconnect and emits 21 custom outbound event names. Game clients send directional input and draw the latest state broadcast by the server. Each nominal 60 Hz server step integrates ball position, checks for paddle collisions or a breached edge, adjusts scores, and emits the current state. The 1v1 game scores on the left and right edges. The 2v2 game assigns paddles to all four edges. The match ends when a team reaches 20 points or a player forfeits. Local play applies a paddle-offset bounce angle and continues scoring until the players leave.

Queue matching scans waiting sockets, groups the first two or four, and uses Fisher–Yates to assign a four-player group. Tournament scheduling shuffles the active roster for each pairing. The per-tick simulation grows with paddles and active pickup state, and delivery adds work per recipient. Client prediction, game resumption, and a fixed tournament bracket are absent. [Physics and complexity](docs/architecture.md#game-engine) · [Event payloads and lifecycles](docs/realtime-protocol.md)

## Instructions

Use Docker Engine and Docker Compose with an isolated checkout, local environment and independently generated TLS files. Supply the `JWT_SECRET`, `DATABASE_URL` and `CORS_ORIGINS` variables in the local backend env file. The full monitoring stack also requires Grafana credential files. The [deployment guide](docs/deployment.md#local-prerequisites-and-configuration) describes the mounts, intended local startup commands and debugger isolation. The commands are derived from source and were not executed in this review.

The Compose setup targets `https://localhost:4043`. After the app services and schema are ready, register and sign in, then open the lobby for local play, matchmaking or tournaments. The dashboard leads to chat and profile controls. Details and game controls are in the [user guide](docs/user-guide.md).

## Curriculum requirements

The review used the local version 21.2 brief. The matrices describe evidence in the repository and the scope of local checks. The brief requires at least 14 module points and assigns two to a major and one to a minor. The team's original module selection, individual allocation and evaluation result could not be established from the available records.

| Mandatory area | Evidence and status |
| --- | --- |
| Web application with frontend, backend and database | Implemented in [frontend](frontend/), [backend](backend/) and [Prisma](backend/prisma/). Full build and integration remain unverified. |
| Team Git history | Public history contains an application import. The original local history and source headers preserve historical authorship evidence. They do not establish a complete work breakdown. |
| Containerized startup | [Compose](docker-compose.yml) and the [Makefile](Makefile) describe startup. Required local environment files and schema drift affect fresh setup. Docker startup remains unverified. |
| Chrome compatibility and clean console | Application browser run unavailable. Diagram rendering is a separate check. |
| Privacy Policy and Terms of Service | No pages or routes for those documents were found. |
| Concurrent users | [Socket rooms, queues and presence](backend/websockets/) support simultaneous connections. Race behavior and load remain unverified. |
| Responsive styling and accessibility | Tailwind, responsive layout and touch input in [pages](frontend/src/pages/). Cross-device and accessibility testing unavailable. |
| Local credentials and example file | Compose reads local env and credential files. No environment example is tracked. |
| Database relations | Six Prisma models and the checked-in SQL. Foreign keys passed an in-memory check. Two schema declarations are missing from the migration output. |
| Sign-up, password hashing and validation | [Auth handlers](backend/api/auth.routes.js) implement registration, bcrypt and login. Validation is partial across forms and API paths. |
| HTTPS | Configured at [Nginx](nginx/nginx.conf). Bundled certificate expired and its key is already public. HTTPS integration remains unverified. |

| Module and weight | Evidence and status |
| --- | --- |
| Use a backend framework · Minor | Fastify routes, plugins and request lifecycle in [server](backend/server.js). Implemented in source. The client has a custom SPA router. |
| Implement real-time features using WebSockets or similar technology · Major | Presence, game snapshots, chat and tournament events in [socket handlers](backend/websockets/). Implemented in source. |
| Allow users to interact with other users · Major | Profiles, chat and friendships in [user routes](backend/api/users.routes.js) and [chat handler](backend/websockets/chatHandler.js). Implemented in source. |
| Use an ORM for the database · Minor | Shared Prisma Client and model queries in [Prisma](backend/prisma/). Implemented in source. |
| File upload and management system · Minor | Avatar upload and content-type/size gates in [user routes](backend/api/users.routes.js). Partial management without a general file library. |
| Support for multiple languages (at least 3 languages) · Minor | English, Turkish and Russian [catalogs](frontend/src/locales/). Catalogs present, full UI coverage unverified. |
| Standard user management and authentication · Major | Registration, login, account data, avatars, friends and presence in [API](backend/api/) and [sockets](backend/websockets/). Implemented in source. |
| Game statistics and match history (requires a game module) · Minor | Save and query logic in [game handler](backend/websockets/gameHandler.js) and [users API](backend/api/users.routes.js). Partial coverage of 2v2 player positions. |
| Implement a complete web-based game where users can play against each other · Major | Two game loops, collision and scoring in [browser](frontend/src/pages/LocalGamePage.ts) and [server](backend/websockets/gameHandler.js). Server scoring paths passed isolated handler checks. |
| Remote players · Major | [Socket-based inputs and snapshots](docs/realtime-protocol.md). Partial support because active games cannot be resumed after disconnect. |
| Multiplayer game (more than two players) · Major | Four-paddle game rooms and team scoring in [game handler](backend/websockets/gameHandler.js). Side scoring passed an isolated handler check. Four-browser synchronization remains unverified. |
| Advanced chat features · Minor | Blocking and invitations in [chat handlers](backend/websockets/chatHandler.js). Partial. Durable chat history, typing indicators and receipts are absent. |
| Implement a tournament system · Minor | [Tournament routes](backend/api/tournaments.routes.js) and [round handling](backend/websockets/tournamentHandler.js). Partial. Pairing is redrawn each round and the tournament settings column is missing from SQL. |
| Game customization options · Minor | Themes, configurable game parameters and SpeedBoost settings in [game preferences](frontend/src/utils/gameSettings.ts). Implemented in source. |
| Monitoring system with Prometheus and Grafana · Major | [Monitoring files](devops/) include two dashboards and a CPU rule. Partial. Endpoint wiring and the SQLite metric producer are unresolved. |
| Introduce an AI Opponent for games · Major | No opponent AI found in the [local](frontend/src/pages/LocalGamePage.ts) or [online](backend/websockets/gameHandler.js) game loop. |

## Documentation

| Guide | Contents |
| --- | --- |
| [Architecture and game engine](docs/architecture.md) | Routing, component and state ownership, game loop, collision examples and complexity |
| [HTTP API](docs/api-reference.md) | All handlers, authentication, requests, responses and error behavior |
| [Realtime protocol](docs/realtime-protocol.md) | Event payloads, rooms, queue sequence and tournament lifecycle |
| [Database](docs/database.md) | Entity relationships, cardinality, constraints, migrations and persistence |
| [Deployment and observability](docs/deployment.md) | Compose topology, storage, proxy routing, TLS and monitoring |
| [User guide](docs/user-guide.md) | Account setup, profiles, chat, controls and tournament participation |

## Project structure

```text
.
├── backend/
│   ├── api/              HTTP route modules
│   ├── middleware/       JWT authentication
│   ├── prisma/           Models, migrations and seed source
│   └── websockets/       Presence, chat, matchmaking, games and tournaments
├── frontend/
│   ├── public/           Static application asset
│   └── src/             Entry point, router, pages, API client and translations
├── devops/
│   ├── grafana/          Dashboards and provisioning
│   └── prometheus/       Scrape and alert rules
├── nginx/                Reverse proxy configuration
├── docs/                 Engineering reference and user guide
├── docker-compose.yml
├── init-ssl.sh
└── Makefile
```

## Testing and known limitations

| Check | Result |
| --- | --- |
| Backend syntax | Node syntax check passed for all 12 JavaScript files. |
| Isolated game handler | Executed the actual game code in a Node VM with stubbed Socket.IO, Prisma and timers. Initial step, paddle bounce, score-20 completion, result-write calls and 2v2 side scoring passed. |
| Migration SQL | All eight scripts executed in in-memory SQLite. Six tables and valid foreign keys. Two structural differences from the Prisma schema were confirmed. |
| Monitoring files | Dashboard JSON was parsed locally. Live scraping, alerts and data panels remain unverified. |
| Build and application browser run | Docker and app dependencies were unavailable. TypeScript type checking, Vite build, backend startup and end-to-end HTTP, socket and tournament verification remain open. |

The bundled TLS key is already public. Treat it as exposed and replace it wherever it was reused. The app currently uses in-memory chat and game state, and an established socket has no per-event token expiry check. The deployment guide describes the expired certificate, development inspector and monitoring port mismatches. [API security notes](docs/api-reference.md) · [Deployment findings](docs/deployment.md)

## Team information and individual contributions

The implementation was developed collaboratively by four 42 students. The following attributions were confirmed from local project records. Two collaborator credits are pending confirmation.

- **Eren Yıldız** (`eryildiz`) is the project owner and the author recorded on the public source import.
- **Hüseyin Demirel** (`hdemirel`) is recorded in the original local Git history and source headers.

### Project management

The available material establishes collaborative development and preserves historical Git and source attribution. It does not establish individual feature ownership, team roles, task allocation, meetings, project-management tools or communication channels.

## Resources and AI assistance

The principal references for this documentation are the checked-in [server](backend/server.js), [browser entry point](frontend/src/main.ts), [schema](backend/prisma/schema.prisma), [game handler](backend/websockets/gameHandler.js) and [Compose topology](docker-compose.yml).

Codex assisted with local repository comparison, source analysis, documentation, diagrams and verification. The historical project implementation and its attribution were preserved. The source tree includes a Vite icon and a Node Exporter dashboard export. The local files did not establish project-wide redistribution terms for those assets. This documentation adds only original text and source-derived Mermaid diagrams.
