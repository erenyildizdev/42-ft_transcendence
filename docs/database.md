# Database design and persistence

[Main README](../README.md) · [Deployment and migration workflow](deployment.md)

Prisma provides one shared `PrismaClient`. The datasource is SQLite, resolved from `DATABASE_URL`. Six models describe users, matches, directed social relationships, and tournament entries. The database stores durable match results and tournament membership. Active sockets, queues, physics state, chat, match pairing and timers stay in process or browser memory. [Client](../backend/prisma/db.js) · [Schema](../backend/prisma/schema.prisma)

## Entity relationships

```mermaid
erDiagram
    USER ||--o{ MATCH : player1
    USER ||--o{ MATCH : player2
    USER |o--o{ MATCH : player3
    USER |o--o{ MATCH : player4
    USER ||--o{ MATCH : matchWinner
    USER ||--o{ FRIENDSHIP : requester
    USER ||--o{ FRIENDSHIP : receiver
    USER ||--o{ BLOCK : blocker
    USER ||--o{ BLOCK : blocked
    USER ||--o{ TOURNAMENT : host
    USER |o--o{ TOURNAMENT : tournamentWinner
    USER ||--o{ TOURNAMENT_PLAYER : participates
    TOURNAMENT ||--o{ TOURNAMENT_PLAYER : contains
    USER {
        int id PK
        string email UK
        string name UK
        string password
        string avatarUrl
        int wins
        int losses
    }
    MATCH {
        int id PK
        int player1Id FK
        int player2Id FK
        int player3Id FK
        int player4Id FK
        int winnerId FK
        int winnerTeam
        string mode
        boolean wasForfeit
    }
    FRIENDSHIP {
        int id PK
        int requesterId FK
        int receiverId FK
        string status
    }
    BLOCK {
        int id PK
        int blockerId FK
        int blockedId FK
    }
    TOURNAMENT {
        string id PK
        string name
        int hostId FK
        int winnerId FK
        string status
        string gameSettingsJson
    }
    TOURNAMENT_PLAYER {
        string id PK
        string tournamentId FK
        int userId FK
        boolean isReady
        boolean isEliminated
    }
```

| Model | Key fields and constraints |
| --- | --- |
| `User` | Auto-increment integer ID, unique name and email, bcrypt hash, optional avatar URL, creation time and counters initialized to zero. |
| `Match` | Auto-increment ID, timestamp, duration in seconds, string mode, two mandatory player slots, two optional slots, team scores, mandatory representative winner, winner team and forfeit flag. Hit/miss fields default to zero. |
| `Friendship` | Unique directed pair `(requesterId, receiverId)`. Status defaults to `PENDING`. The API promotes it to `ACCEPTED` or deletes the row. |
| `Block` | Unique directed pair `(blockerId, blockedId)`. Application checks can look in both directions. |
| `Tournament` | CUID, name, host, optional winner, creation time, status initialized to `LOBBY`, and a JSON string for game settings. |
| `TournamentPlayer` | CUID, unique `(tournamentId, userId)`, ready and eliminated booleans initialized to false. |

A match's top-side or bottom-side teammate may occupy an optional slot. The writer stores one representative from the winning team as `winnerId`, while stats update every winning/losing ID. Optional player and tournament-winner references use `SET NULL` on deletion in the SQL. Required references restrict deletion. The tournament deletion handler therefore removes player rows first. Directional uniqueness does not enforce an unordered friendship pair or a global one-active-tournament rule. Those checks occur in route code. [Migration history](../backend/prisma/migrations/) · [Match writes](../backend/websockets/gameHandler.js)

## Migration sequence

| Date | Change represented by the migration |
| --- | --- |
| 2025-09-06 | Create `User` and a unique email index. |
| 2025-09-13 | Add user win/loss counters. |
| 2025-09-16 | Create `Match`, then rebuild it to add `mode`. |
| 2025-09-25 | Add `Friendship` and `Block` with directed unique keys. |
| 2025-09-26 | Add nullable `User.avatarUrl`. |
| 2025-09-28 | Add `Tournament` and `TournamentPlayer`. |
| 2025-09-29 | Rebuild `Tournament` with a required name. |

All eight checked-in SQL scripts were applied in order to an in-memory SQLite database. The resulting schema contained six tables and passed `PRAGMA foreign_key_check`. Two schema declarations were absent from the resulting SQL structure. `Tournament.gameSettingsJson` had no column, and `User.name` had no unique index. The application routes depend on those declarations. This check did not start Prisma Client or run the seed script. [SQL files](../backend/prisma/migrations/) · [Prisma schema](../backend/prisma/schema.prisma) · [Seed source](../backend/prisma/seed.js)

## Data access and consistency

- Login and authentication use unique user lookups. Profile queries use explicit field projections. Recent match history selects at most ten rows and filters only the first two player slots. [Auth](../backend/api/auth.routes.js) · [Users](../backend/api/users.routes.js)
- Stats increments use two `updateMany` calls for the opposing teams, then a match row is inserted. The calls catch persistence errors separately, with no transaction across all three. The normal game loop does not update the stored hit/miss fields. [Game handler](../backend/websockets/gameHandler.js)
- Friendship block creation deletes existing friendship rows before inserting a block. Those operations are separate. Multi-request concurrency may violate application-level assumptions before a database constraint rejects a write. [Social routes](../backend/api/users.routes.js)
- Tournament creation uses a nested player creation. Subsequent join/readiness/finish and elimination paths use individual writes and separate notifications. This persists membership and status but does not persist a recoverable bracket or countdown. [Tournament routes](../backend/api/tournaments.routes.js) · [Pairing handler](../backend/websockets/tournamentHandler.js)

SQLite keeps persistence in a single file without a separate database Compose service. The location depends on `DATABASE_URL`. Avatar files and live room state are managed outside the relational schema.
