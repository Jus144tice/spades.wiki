# Architecture

## Overview

The application uses a client-server architecture with real-time communication via Socket.io.

```
┌─────────────────────────────┐      ┌──────────────────────────────────┐
│  React Client (Vite)        │      │  Express Server                  │
│                             │      │                                  │
│  Screens:                   │ WS   │  Socket Handlers                 │
│    JoinScreen               │◄────►│    Lobby events                  │
│    LobbyScreen              │      │    Game events                   │
│    GameScreen               │      │    Reconnection                  │
│                             │      │                                  │
│  Context Providers:         │      │  Game Engine                     │
│    GameContext (state)       │      │    GameState (state machine)     │
│    SocketContext (ws)        │      │    Scoring, Tricks, Deck         │
│    AuthContext (user)        │      │                                  │
│    PreferencesContext        │      │  Bot AI                          │
│                             │      │    Bidding, Card Play, Memory    │
│  Components:                │      │                                  │
│    Hand, Scoreboard,        │ HTTP │  Lobby Manager                   │
│    TrickArea, BidPanel,     │◄────►│    Room CRUD, Team assignment    │
│    PlayerSeat, Modals...    │      │    Pause/Resume, Bots            │
│                             │      │                                  │
└─────────────────────────────┘      │  PostgreSQL                      │
                                     │    Sessions, Stats, Leaderboard  │
                                     └──────────────────────────────────┘
```

## Server

### Entry Point (`server/index.js`)

Sets up Express with:
- Session management (PostgreSQL-backed via connect-pg-simple)
- Passport.js Google OAuth authentication
- REST API routes for stats, preferences, and leaderboard
- Socket.io server with session sharing
- Static file serving for production builds

### Socket Handlers (`server/socketHandlers.js`)

All game logic flows through socket events. Key handlers:

| Event | Direction | Description |
|-------|-----------|-------------|
| `create_lobby` | Client → Server | Create a new room |
| `join_lobby` | Client → Server | Join by room code |
| `leave_lobby` | Client → Server | Leave current room |
| `start_game` | Client → Server | Host starts the game |
| `place_bid` | Client → Server | Submit a bid |
| `play_card` | Client → Server | Play a card |
| `game_started` | Server → Client | Game begins, receive hand |
| `bid_placed` | Server → Client | A player bid |
| `card_played` | Server → Client | A card was played |
| `trick_won` | Server → Client | Trick complete, winner info |
| `round_scored` | Server → Client | Round results with breakdown |
| `game_over` | Server → Client | Game ended, winner declared |

The server also handles: `add_bot`, `fill_with_bots`, `remove_bot`, `assign_team`, `auto_assign_teams`, `update_game_settings`, `fill_seat`, `fill_seat_with_bot`, `rejoin`, `ready_for_next_round`, `return_to_lobby`, `send_chat`, `request_room_list`.

### Game State Machine (`server/game/GameState.js`)

The core game engine. Manages phases, hands, bids, tricks, and scoring.

```
          ┌──────────┐
          │ bidding   │ ← Players submit bids in turn order
          └────┬─────┘
               │ all bids in
          ┌────▼─────┐
          │ playing   │ ← Players play cards, tricks resolve
          └────┬─────┘
               │ all tricks played
          ┌────▼─────┐
          │ scoring   │ ← Round scored, check for winner
          └────┬─────┘
               │
          ┌────▼──────────┐
          │ winner found?  │
          │  No → bidding  │ (new round, rotate dealer)
          │  Yes → gameOver│
          └───────────────┘
```

Key methods:
- `placeBid(playerId, bid, options)` — Validates and records a bid
- `playCard(playerId, card)` — Validates, plays card, resolves tricks
- `startNewRound()` — Deals new hands, resets state
- `getStateForPlayer(playerId)` — Returns sanitized state (only your hand)
- `replacePlayer(oldId, newId, name)` — Remaps all player-keyed state for reconnection

### Scoring (`server/game/scoring.js`)

Pure function that takes bids, tricks, and current scores, returns round results:
- Nil/blind nil bonuses and penalties
- Combined team bid scoring with overtrick tracking
- Book penalty at configurable threshold
- 10-trick bonus
- Spoiler 2x multiplier (bids and bonuses, not overtricks)
- Moonshot instant-win detection

### Lobby Manager (`server/lobby.js`)

Manages room state separate from game state:
- Room creation with 4-letter codes
- Player join/leave with host transfer
- Bot management (add, fill all, remove)
- Team assignment (manual and auto-shuffle)
- Game settings validation and updates
- Pause/resume when players leave mid-game
- Seat filling (human spectator or bot replacement)
- Room list for the browser

### Bot Turns

Bot turns are scheduled with a random delay (800-2000ms) to feel natural. The flow:

1. `scheduleBotTurn()` sets a timeout
2. `executeBotTurn()` calls `botPlayCard()` or `botBid()`
3. Result is processed through the same `processCardPlay()` / `handleRoundOver()` path as human plays
4. Next turn is broadcast to all clients

### AFK Management (`server/afkManager.js`)

Tracks consecutive turn timeouts per player:
- Normal timeout: 60 seconds
- After 3 consecutive timeouts: switches to 5-second "fast" timer
- AFK players get auto-played (lowest valid card)
- Round summary and game over also have auto-advance timers

## Client

### Screen Flow

```
LoginScreen → JoinScreen → LobbyScreen → GameScreen
                  ↑                           │
                  └───────────────────────────┘
                        (leave / game over)
```

### State Management (`client/src/context/GameContext.jsx`)

A React context with `useReducer` managing all game state. 30+ action types handle every server event. Key state fields:

- `screen` — Current screen (join / lobby / game)
- `phase` — Game phase (bidding / playing / gameOver)
- `hand` — Current player's cards
- `bids`, `tricksTaken` — Per-player bid and trick counts
- `currentTrick` — Cards played in current trick
- `scores`, `books` — Per-team running totals
- `players` — Player list with team assignments and seat indices

### Socket Events (`client/src/context/GameContext.jsx`)

The GameContext registers listeners for all server events inside a `useEffect`. Events dispatch reducer actions that update state, triggering React re-renders.

A trick display delay (1500ms) is managed via refs to show the completed trick before clearing.

### Layout System

**4-Player:** CSS grid with fixed positions (top, left, right, bottom).

**5-8 Player:** Polygon layout using computed CSS positions. `getSeatPosition(offset, layoutSeats)` returns `left` and `top` percentages based on trigonometric placement around a circle.

### Key Components

| Component | Description |
|-----------|-------------|
| `Hand` | Fan of cards with tap/click to play, legal move validation, queuing |
| `Scoreboard` | Per-team scores, books, bid tracker, round history |
| `TrickArea` | Central play area showing current trick cards |
| `BidPanel` | Bid selection grid with blind nil option |
| `PlayerSeat` | Player name, team badge, turn indicator, timer |
| `RoundSummaryModal` | Detailed score breakdown after each round |
| `GameOverModal` | Final scores, round history, play again option |

## Database

PostgreSQL stores:
- **Sessions** — Server-side session storage via connect-pg-simple
- **Users** — Google OAuth profiles
- **User preferences** — Card sort order, table color
- **Game results** — Per-player stats for every completed game
- **Leaderboard queries** — Aggregate stats with mode-specific filtering

Schema is auto-created on first server start from `server/db/schema.sql`.
