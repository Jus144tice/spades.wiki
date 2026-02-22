# Lobby & Matchmaking

## Room Lifecycle

```
Create Room → Configure Settings → Assign Teams → Start Game → Play → Game Over → Return to Lobby
                                                                          ↑              │
                                                                   (pause/resume)        │
                                                                          ↓              ▼
                                                                    Fill Vacant Seats    Leave
```

## Creating a Room

The host creates a room and gets a 4-letter room code (e.g., `ABCD`). The code uses only unambiguous characters (no I, O, 0, 1) to avoid confusion when sharing.

Room codes are unique and case-insensitive for joining.

## Joining

Players can join by:
1. **Room code** — Enter the 4-letter code directly
2. **Room browser** — Browse available rooms with filtering by mode, status, and rules

If a game is already in progress, new joiners become **spectators** (team: null). They can see the game but can't play until a seat opens up.

Maximum room capacity is 10 (players + spectators combined).

## Team Assignment

Teams must be assigned before the game can start. The host can:

- **Manually assign** — Click a player into a specific team slot
- **Randomize Teams** — Auto-shuffle all players into random team assignments
- **Unassign** — Move a player back to spectator

Team structure is determined by the game mode (see [Game Modes](Game-Modes)). Each team has a fixed size — the host can't put 3 players on a 2-player team.

Changing the game mode **resets all team assignments** since team structures differ between modes.

## Bots

The host can add AI bot players to fill seats:

- **+ Add Bot** — Adds one bot to the room
- **Fill with Bots** — Fills all remaining empty slots with bots at once
- **Remove** — Kick a specific bot (only before the game starts)

Bots get randomized names from a pool of prefix + name combos (e.g., "Slick Malik", "Lucky Keisha"). Names are guaranteed unique within a room.

Bots are treated as regular players for team assignment — they need to be placed on a team before the game can start.

## Game Settings

The host can configure rules before starting:

| Setting | Default | Options |
|---------|---------|---------|
| Game Mode | 4 players | 3, 4, 5, 6, 7, 8 |
| Win Target | 500 | 100–1000 (step 50) |
| Book Threshold | 10 | 5–15 |
| Blind Nil | Off | On / Off |
| Moonshot | On | On / Off |
| 10-Trick Bonus | On | On / Off |

Non-host players can see the settings but can't change them.

Settings are validated server-side — values are clamped to valid ranges and invalid game modes are rejected.

## Starting the Game

The host can start when:
1. Every team has the correct number of players assigned
2. The start button is enabled

Spectators (unassigned players) remain in the room and can watch the game.

On start, the server:
1. Validates team completeness
2. Arranges seating (partners across from each other)
3. Creates the GameState
4. Deals cards
5. Broadcasts `game_started` to all players

## Mid-Game: Pause & Resume

### When a Player Leaves

If a player leaves during an active game (not game over), the game **pauses**:
- The departing player's seat is marked **vacant**
- All players see a pause overlay listing vacant seats
- The game state is preserved — hands, bids, tricks all intact

### Filling Vacant Seats

Two options are available to resume:

1. **Replace with Bot** (host only) — A bot takes over the departing player's seat, hand, and bid/tricks state
2. **Take Seat** (spectators) — A spectator can claim the vacant seat and continue playing

When all vacant seats are filled, the game **automatically resumes** from exactly where it paused.

If multiple players leave, all seats must be filled before resuming.

### Leave Room Button

During a game, players see a subtle "Leave Room" button in the bottom-left corner. Clicking it shows a confirmation dialog since leaving pauses the game for everyone.

The button is hidden during:
- Game pause overlay (already showing seat management UI)
- Game over (separate exit controls exist)

## Disconnection & Reconnection

If a player's connection drops (browser close, network issue):

1. A **60-second reconnection timer** starts
2. Other players see the disconnected player's status change
3. If the player reconnects within 60 seconds:
   - Socket is remapped to the existing player
   - Full game state is sent to the reconnected client
   - Game continues seamlessly
4. If the timer expires:
   - Player is permanently disconnected
   - Same pause behavior as voluntary leave

Reconnection is handled via the `rejoin` socket event using the player's persistent `userId` from Google OAuth.

## Room Browser

The room browser shows all active rooms with human players. Each room card displays:

- Room code and host name
- Player count and spectator count
- Game status (waiting / playing / paused)
- Current round and scores (if in-game)
- Game settings tags (win target, special rules)

### Filtering

- **By mode:** 3P, 4P, 5P, 6P, 7P, 8P
- **By status:** Waiting, Playing, Paused
- **By rules:** Blind Nil, Moonshot, 10-Trick Bonus (tri-state: any / on / off)

### Sorting

- Newest first (default)
- By player count
- By win target (ascending / descending)

## Chat

Each room has a chat sidebar available in both lobby and game screens:
- Player messages show sender name
- System messages (joins, leaves, game events) have no sender
- 200-character message limit
- Chat history persists for the room's lifetime
