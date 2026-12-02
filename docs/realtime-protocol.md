# Socket.IO and game lifecycle

[Main README](../README.md) · [Physics and system architecture](architecture.md) · [HTTP API](api-reference.md)

## Connection and state

The Fastify HTTP server hosts Socket.IO at `/api/socket.io`. Nginx forwards `/api/` with upgrade support. The browser uses the same origin and sends a JWT in the handshake `auth.token`. The server verifies it, loads a user projection, and attaches that user to the socket. Socket events share a single authenticated connection. There is no application-managed message acknowledgement or replay log. [Server setup](../backend/server.js) · [Browser client](../frontend/src/socket.ts) · [Socket middleware](../backend/websockets/index.js)

One process stores `onlineUsers` by user ID, two waiting arrays by `1v1` and `2v2`, and `gameRooms` by room ID. Each playing socket has `gameRoom`. A new socket for an already-online user causes `forceDisconnect` and closes the old connection. Presence is then broadcast. Tournament lobby rooms use the tournament ID, and game rooms are separate. Match readiness and countdown references live in process-local objects keyed by tournament ID.

## Client-to-server event inventory

| Event | Payload | Handler behavior |
| --- | --- | --- |
| `requestUserList` | None | Return current online-user list to the requester. |
| `chat message` | Message value | Construct a public message and deliver to connected peers allowed by the block checks. |
| `private message` | `{ recipientId, message }` | Look up a distinct online recipient, echo to sender and deliver to unblocked recipient. |
| `joinMatchmaking` | `{ mode, customSettings }` | Append once to a recognized pool and try to fill a game. |
| `leaveGameOrLobby` | None | Remove queue entries and invoke game/forfeit cleanup. |
| `client_ready_for_game` | None | If already assigned a game, send its start metadata to this socket. |
| `playerMove` | `{ direction }` with `up` or `down` | Locate the sender's active paddle, step along its axis and clamp it within the arena. |
| `invite_to_game` | `{ recipientId }` | Deliver invitation to a distinct online target when there is no block between the users. |
| `invitation_response` | `{ inviterId, accepted }` | On acceptance, attempt cleanup of current games and then create a private 1v1 room. On rejection, notify the inviter. |
| `join_tournament_lobby` | `{ tournamentId }` | Join the room with that ID. |
| `leave_tournament_lobby` | `{ tournamentId }` | Leave the room only. |
| `leave_tournament` | `{ tournamentId }` | Forfeit an active tournament game or mark a tournament entry eliminated and recalculate pairing. |
| `request_current_match` | `{ tournamentId }` | Replay the current pending pair, when one is recorded. |
| `player_ready_for_next_match` | `{ tournamentId }` | Count a selected player once. Start countdown when both have confirmed. |
| `disconnect` | Socket.IO lifecycle event | Remove queue/presence, clean up current match and check in-progress tournament participation. |

[Connection handlers](../backend/websockets/index.js) · [Matchmaker](../backend/websockets/gameHandler.js) · [Chat handlers](../backend/websockets/chatHandler.js) · [Tournament handlers](../backend/websockets/tournamentHandler.js)

## Server-to-client event inventory

| Event | Audience | Payload and purpose |
| --- | --- | --- |
| `forceDisconnect` | Previous socket for account | Reason string. Browser clears its session. |
| `update user list` | All sockets or requester | Presence entries containing account ID, socket ID, name and email. |
| `chat message` | Sender and permitted peers | Public `{ type, sender, content }` or private `{ type, sender, recipient, content }`. Private sender and recipient are objects with ID and name. |
| `friendship_updated` | Affected online user | No payload. Triggers an HTTP refresh in relevant views. |
| `updateQueue` | Current sockets in affected pool | `{ queueSize, requiredSize }`. |
| `gameStart` | Match room or already-assigned requester | Player descriptors, mode, canvas and paddle dimensions, optional tournament ID. |
| `gameStateUpdate` | Match room | Whole current game state including ball, paddles, scores and power-up state. |
| `gameOver` | Completed room or remaining peers on forfeit | `{ winners, losers, reason }`. Reason is `score` or `forfeit`. |
| `game_invitation` | Invitee | `{ inviter: { id, name } }`. |
| `invitation_declined` | Inviter | `{ recipient: { id, name } }`. |
| `game_invite_failed` | Invitee | `{ reason }` if a player is busy after cleanup. No matching listener was found in the browser socket module. |
| `go_to_invited_game` | Invited match players | No payload. Browser navigates to the game view. |
| `tournament_list_updated` | All sockets | No payload. Reload discovery list. |
| `tournament_lobby_updated` | Tournament room | No payload. Reload lobby details. |
| `tournament_deleted` | Tournament room | No payload. Lobby view returns to the list. |
| `tournament_started` | Tournament room | `{ tournament }` with updated state and player projection. |
| `tournament_update` | Tournament room | `{ players }` after elimination or departure updates. |
| `new_match_starting` | Tournament room or requester | `{ player1, player2 }`, each with ID and name. |
| `match_countdown` | Tournament room | `{ secondsLeft }` for the selected match. |
| `go_to_match` | Selected pair | No payload. Browser navigates to the online game. |
| `tournament_finished` | Tournament room | `{ winner }`, with null possible when there are no active players. |

`chat_error` has a browser listener, with no emitter in the server source. The browser's Socket.IO client receives `connect_error` when middleware rejects the connection or the transport fails. State is rebuilt from snapshots, with no application-level delta format, prediction, or offline delivery. [Browser connection](../frontend/src/socket.ts) · [Online view](../frontend/src/pages/OnlineGamePage.ts) · [Dashboard](../frontend/src/pages/DashboardPage.ts)

## Matchmaking and delivery

Queue insertion first checks the socket ID across both arrays. The first two or four queued sockets are removed when the required size is met. Settings come from the first dequeued socket. In 1v1, the first and second sockets occupy left and right. In 2v2, the code uses an in-place Fisher–Yates shuffle with a random index in the remaining prefix. It assigns one vertical and one horizontal edge to each team, with a random top/bottom assignment. There is no ranking or skill score. The accepted invitation path instead makes a direct 1v1 room with its own defaults. [Matchmaker](../backend/websockets/gameHandler.js) · [Shuffle](../backend/utils/arrayUtils.js)

```mermaid
sequenceDiagram
    participant A as Player A
    participant S as Socket.IO and game handler
    participant B as Player B
    participant D as Prisma
    A->>S: joinMatchmaking mode 1v1
    S-->>A: updateQueue
    B->>S: joinMatchmaking mode 1v1
    S->>S: Remove first two sockets and join game room
    S-->>A: gameStart
    S-->>B: gameStart
    B->>S: client_ready_for_game
    S-->>B: Replay gameStart metadata
    A->>S: playerMove direction
    loop Nominal sixty updates per second
        S->>S: Step ball, detect collisions and score
        S-->>A: gameStateUpdate
        S-->>B: gameStateUpdate
    end
    S->>D: Update counters and create match at score 20
    S-->>A: gameOver reason score
    S-->>B: gameOver reason score
```

The regular completion path stops the interval and detaches the two or four sockets. It does not remove the completed entry from `gameRooms` in that path. Cleanup for a disconnect or leave can record a forfeit, notify surviving sockets and delete the room entry. A forfeit is assigned to the leaving player's team and its opposing team wins. A room disconnect does not resume the same match on reconnection. The first `gameStart` uses the call's match mode. A metadata replay and match persistence can instead read the configuration-overlaid `game.mode`. [Game loop](../backend/websockets/gameHandler.js) · [Connection cleanup](../backend/websockets/index.js)

## Tournament lifecycle

The host creates a `LOBBY` with their own entry. A join is allowed up to eight players. The start route checks a minimum of four and readiness of every player, sets `IN_PROGRESS`, emits the update, and schedules pairing after two seconds.

```mermaid
flowchart TD
    Lobby["LOBBY · collect participants and ready flags"] -->|"Host starts after readiness check"| Active["IN_PROGRESS · load surviving entries"]
    Active --> Count{"More than one active player?"}
    Count -->|no| End["FINISHED · persist winner and broadcast"]
    Count -->|yes| Pair["Shuffle survivors; record first two"]
    Pair --> Ready["Both selected players confirm"]
    Ready --> Clock["Broadcast 3, 2, 1, 0 countdown"]
    Clock --> Valid{"Both entries valid and both sockets online?"}
    Valid -->|no| Active
    Valid -->|yes| Play["Create a 1v1 match room"]
    Play --> Losers["On match end mark losers eliminated"]
    Losers -->|"Schedule next pairing after three seconds"| Active
```

This is sequential elimination by re-pairing surviving players. It does not persist a fixed bracket, round order, or pending matchup. Pair confirmation and countdown state are memory-only. Departures can cancel a countdown, mark a player eliminated and trigger a new pairing. The database stores entrants, flags and final winner. [Tournament HTTP lifecycle](../backend/api/tournaments.routes.js) · [Pairing and progression](../backend/websockets/tournamentHandler.js)

## Control and data boundaries

HTTP and handshake authentication are distinct from event-level authorization. Several tournament room operations use the room ID without verifying membership in the handler. Invitation acceptance lacks a persisted invitation record. Keep room and message serialization restricted to explicit public fields. In particular, the tournament match builder loads full user records into game-player objects, and snapshots can include fields intended only for persistence. The code needs an explicit client-safe projection before public deployment. No user records were used for this review.
