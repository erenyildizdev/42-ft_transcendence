# HTTP API reference

[Main README](../README.md) · [Real-time protocol](realtime-protocol.md)

This inventory follows the registered Fastify routes at the documented public revision. The three route plugins are mounted at `/api`. `GET /` is a backend health response, while Nginx's public root forwards to the frontend. Files beneath `/uploads/` are served by the static plugin rather than an application route handler. The tables describe normal JSON responses and explicit errors in the source. Build and application execution were unavailable on the verification host. [Server setup](../backend/server.js) · [Proxy](../nginx/nginx.conf)

## Authentication

Protected routes require `Authorization: Bearer <token>`. The middleware verifies the signature and expiry with `JWT_SECRET` and checks that the user still exists. It returns `401` for missing or invalid credentials. The frontend adds the header in `apiFetch`. An HTTP `401` from that wrapper clears the browser token and socket before navigation to login. [Middleware](../backend/middleware/authenticate.js) · [Fetch wrapper](../frontend/src/api/api.ts)

| Method and path | Request | Success | Explicit errors |
| --- | --- | --- | --- |
| `GET /` | None | `{ status }` from Fastify | — |
| `POST /api/register` | `{ email, name, password }` | `201` user record with the password field omitted | `400` missing field, `409` identifier conflict, `500` other persistence failures |
| `POST /api/login` | `{ email, password }` | `{ token }` | `400` missing field, `401` invalid login, `500` unexpected error |

Registration hashes the password with bcrypt cost 10. Login finds the user by unique email, compares the password and signs a one-hour JWT carrying `userId` and `email`. The browser stores the token in `localStorage`. The implementation has no refresh-token or server-side logout endpoint. Existing unexpired tokens are not revoked by changing a password. [Auth routes](../backend/api/auth.routes.js) · [Login page](../frontend/src/pages/LoginPage.ts)

```mermaid
sequenceDiagram
    participant B as Browser login page
    participant N as Nginx
    participant F as Fastify auth route
    participant D as Prisma and SQLite
    B->>N: POST /api/login
    N->>F: Proxy login request
    F->>F: Require email and password
    F->>D: Find user by email
    D-->>F: User and stored bcrypt hash
    F->>F: bcrypt compare
    alt Valid credentials
        F->>F: Sign one-hour JWT
        F-->>B: JSON token via proxy
        B->>B: Store token and navigate to dashboard
    else Invalid credentials
        F-->>B: HTTP 401 via proxy
    end
```

## Profiles, uploads, and match history

All six routes below use the common authentication pre-handler. The owner of the self-profile is determined from the JWT. The user-by-ID profile omits email and credentials. [User handlers](../backend/api/users.routes.js)

| Method and path | Request | Success and behavior | Explicit errors beyond auth |
| --- | --- | --- | --- |
| `GET /api/profile` | None | Own ID, email, name, creation time, wins, losses, optional avatar URL | `404` missing user |
| `PATCH /api/profile` | `{ name }` | Trim and store nonempty name. Returns `{ id, email, name }` | `400` invalid name, `409` duplicate, `500` update failure |
| `POST /api/profile/change-password` | `{ currentPassword, newPassword }` | Verify current bcrypt hash, hash the replacement, return message | `400` missing fields, `401` mismatch, `404` absent user, `500` failure |
| `POST /api/profile/avatar` | Multipart file | Write avatar using authenticated ID and original extension. Store URL and return `{ message, avatarUrl }` | `400` missing file or rejected MIME, `500` processing failure inside the guarded block |
| `GET /api/users/:id` | Integer-style path ID | Public-facing profile projection for an authenticated requester | `400` invalid ID, `404` missing user |
| `GET /api/users/:id/matches` | Integer-style path ID | Latest ten matching records in descending creation order, with first two player labels | `400` invalid ID, `500` query failure |

The upload handler accepts declared JPEG, PNG, and GIF MIME values. Fastify multipart and Nginx both set 10 MB limits. The source buffers the file before storing it in `backend/uploads/avatars/` and serves the resulting URL through Nginx. MIME declarations are not verified against file bytes. Writing the same path replaces its contents, but a changed extension can leave an old file. There is no avatar-delete route. Filesystem write and database update are separate operations. Match-history filtering only checks `player1Id` and `player2Id`, so participation in slots three or four alone will not appear. [Upload and history code](../backend/api/users.routes.js)

## Friends and blocks

The seven routes below use the authenticated identity. The server reports friendship changes to sockets for affected online users. [Social handlers](../backend/api/users.routes.js)

| Method and path | Request | Success and scope | Explicit errors beyond auth |
| --- | --- | --- | --- |
| `GET /api/friends` | None | `{ friends, pendingRequests, sentRequests }` for current user | `500` query failure |
| `GET /api/friends/status/:targetId` | Target ID | `friendshipStatus`, optional `friendshipId` and `isBlocked`. Status can be `none`, `friends`, `pending_sent`, `pending_received`, or `blocked_by_them` | `400` invalid target or self, `500` query failure |
| `POST /api/friends/request/:targetId` | Target ID | `201` pending directional row. Checks both request directions and blocks | `400` self, `403` block, `409` existing edge |
| `POST /api/friends/respond/:friendshipId` | `{ accept }` | Recipient of pending edge can accept it or delete it. Returns affected row | `404` missing or out-of-scope pending row |
| `DELETE /api/friends/by-ship/:friendshipId` | Friendship ID | Either participant can remove their edge. Returns message | `404` missing or out of scope |
| `POST /api/users/:targetId/block` | Target ID | Delete friendship in either direction, write directed block, return `201` row | `400` self, `409` existing block |
| `DELETE /api/users/:targetId/unblock` | Target ID | Delete current user's directed block. Returns message | `404` block deletion failure |

Friendship and blocking use directional unique keys. The block workflow performs friendship deletion and block creation as separate writes. Several handlers rely on parsing and truthiness checks instead of complete schema validation. [Schema](database.md) · [Frontend wrappers](../frontend/src/api/users.ts)

## Tournaments

The eleven routes use the common authentication pre-handler. Host checks cover deletion, start and settings updates. Readiness applies to the caller's membership row. Join checks `LOBBY`, a cap of eight, and whether the caller already has an active, non-eliminated entry elsewhere. [Tournament handlers](../backend/api/tournaments.routes.js)

| Method and path | Request | Success and behavior | Explicit errors beyond auth |
| --- | --- | --- | --- |
| `GET /api/tournaments` | None | Lobbies newest first, including host label, player IDs and count | `500` |
| `POST /api/tournaments` | No body consumed | Create named lobby with host as first unready member | `409` already active, `404` host missing, `500` |
| `GET /api/tournaments/my-active-tournament` | None | Active `{ id, status }` or `204` | `500` |
| `GET /api/tournaments/:id` | Tournament ID | Details with members and selected user/winner fields | `404`, `500` |
| `POST /api/tournaments/:id/join` | Tournament ID | Add current user and return updated lobby | `409` already active, `404`, `403` closed/full, `500` |
| `DELETE /api/tournaments/:id/leave` | Tournament ID | Non-host leaves lobby. Returns `{ success, message }` | `404`, `403` wrong status or host, `500` |
| `DELETE /api/tournaments/:id` | Tournament ID | Host deletes lobby members and lobby. Returns success/message | `404`, `403` nonhost or wrong status, `500` |
| `POST /api/tournaments/:id/ready` | `{ isReady: boolean }` | Change current member readiness | `400` wrong type, `404` no membership, `500` |
| `POST /api/tournaments/:id/start` | Tournament ID | Host starts a lobby with at least four players, all ready. Schedules next match | `404`, `403` nonhost, `409` wrong status, `400` readiness/count, `500` |
| `GET /api/tournaments/:id/settings` | Tournament ID | Parse stored JSON and overlay defaults for mode, speeds and power-up options | `404`, `500` |
| `POST /api/tournaments/:id/settings` | Settings object | Host stores serialized body. Returns success/message | `404`, `403` nonhost, `500` |

The placement of authentication and host checks does not imply membership authorization for all reads or all sockets. Write groups around tournament mutation and game results can complete partly. See [game lifecycle and invariants](realtime-protocol.md). [Frontend wrappers](../frontend/src/api/tournaments.ts)

## Validation and operational boundaries

HTTP protection combines token verification and handler-specific checks on account, friendship, or tournament ownership. The app uses a configured CORS allowlist, but CORS is separate from authentication. The code has no configured request rate limiter or login-attempt policy. It uses browser storage for the bearer token. Account templates that interpolate display data should consistently encode values for their HTML context. File upload validation checks the declared MIME and size, and transport security depends on the reverse proxy and deployed key material. These findings come from code and configuration review. No authenticated app sessions or attack tests were run. [Server](../backend/server.js) · [Browser rendering](../frontend/src/pages/DashboardPage.ts) · [TLS configuration](deployment.md)
