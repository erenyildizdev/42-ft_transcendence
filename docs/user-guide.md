# User guide

[Back to README](../README.md)

The following workflow comes from the checked-in pages and handlers. For configuration and current startup limitations, see the [deployment guide](deployment.md).

## Account and dashboard

1. Open the application and choose **Register**. Enter a name, email and password. Once registered, sign in with the registered email and password.
2. The dashboard is the entry point for chat, friends and navigation. Public chat is shown to eligible connected users. Private messages go to the selected online recipient. The application does not save chat history to SQLite.
3. Open a user's profile to view their display name, avatar and game counters. Use the friend controls to send or respond to a request, or remove a friend. Blocking limits chat delivery between the two accounts. Profile editing is available for your own account.
4. In profile editing, change your name, password or avatar. The file picker offers JPEG and PNG. The backend accepts declared JPEG, PNG and GIF with a 10 MB limit. Match history shows a limited list and currently selects matches where the profile owner occupies one of the first two player slots.
5. Use logout to clear the browser session and close the socket. The language selector offers English, Turkish and Russian.

[Pages](../frontend/src/pages/) · [Account and social API](api-reference.md) · [Chat rules](realtime-protocol.md)

## Play Pong

Open the lobby to choose local or online play. Game settings expose the options wired into the game pages, including visual choices and SpeedBoost pickups. Browser settings are local to the device. The first queued player's settings supply the ordinary online match settings.

| Mode | Workflow | Controls and result |
| --- | --- | --- |
| Local | Start a two-player game on one device. | Left paddle `W`/`S`, right paddle up/down arrows. Touch controls and a fullscreen action are also provided. The page keeps score during play. |
| Online 1v1 | Enter the two-player queue and wait for a second connection. | Control the assigned vertical paddle. A ball crossing the opponent's side scores. The match ends at 20 points or on forfeit. |
| Online 2v2 | Enter the four-player queue and wait for the lobby to fill. | Use `W`/`S`, up/down arrows, or the on-screen controls. The server moves your paddle along its assigned vertical or horizontal axis. Breaching any edge scores against its team. |

Returning from the online game or losing the connection can end the active match. A fresh connection does not recreate a live game. See the [game engine](architecture.md#game-engine) and the [realtime protocol](realtime-protocol.md) for timing, scoring and message flow.

## Join a tournament

1. Open **Tournaments** from the lobby and select an available tournament. Participants mark themselves ready in the lobby. The creator can set options and start once all four to eight participants are ready.
2. Join before the start and remain online. When paired, follow the match notification to the play view and confirm readiness. Both assigned players must be ready for the countdown.
3. Play the selected match. A loss eliminates the player, and the remaining roster is shuffled again before selecting the next pair. The completed tournament records its winner in SQLite.

The current SQL migrations omit the settings column used by the tournament routes. Tournament screens and transitions are documented from the source and were not exercised against a live stack.

[Tournament API](api-reference.md) · [Tournament lifecycle](realtime-protocol.md) · [Database findings](database.md)
