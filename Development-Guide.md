# Development Guide

## Prerequisites

- **Node.js 18+**
- **PostgreSQL** running locally (or remote connection string)
- **Google OAuth credentials** (Client ID and Secret)

## Setup

### 1. Clone and install

```bash
git clone https://github.com/Jus144tice/spades.git
cd spades
npm install
cd client && npm install && cd ..
```

### 2. Set up PostgreSQL

```bash
psql -U postgres -c "CREATE DATABASE spades;"
```

The schema auto-creates on first server start. Or manually:

```bash
psql -U postgres -d spades -f server/db/schema.sql
```

### 3. Configure environment

Create a `.env` in the project root:

```
DATABASE_URL=postgresql://postgres:yourpassword@localhost:5432/spades
GOOGLE_CLIENT_ID=your-google-client-id
GOOGLE_CLIENT_SECRET=your-google-client-secret
SESSION_SECRET=any-random-string-here
```

### 4. Google OAuth setup

1. Go to [Google Cloud Console](https://console.cloud.google.com/apis/credentials)
2. Create OAuth 2.0 Client ID (Web application)
3. Add redirect URIs:
   - `http://localhost:3000/auth/google/callback` (development)
   - `https://yourdomain.com/auth/google/callback` (production)

### 5. Run in development

```bash
npm run dev
```

Starts both Express (port 3001) and Vite dev server (port 3000). Open `http://localhost:3000`.

### 6. Production build

```bash
npm run build
npm start
```

Server runs on port 3001, serving the client from `client/dist/`.

## Testing with ngrok

For multi-device testing:

```bash
ngrok http 3000
```

Add the ngrok URL as a redirect URI in Google Cloud Console:
```
https://your-subdomain.ngrok-free.dev/auth/google/callback
```

## Project Structure

```
spades/
  client/                      # React frontend (Vite)
    src/
      components/              # UI components
        Hand.jsx               # Card fan display with play/queue logic
        Scoreboard.jsx         # Team scores, bid tracking, round history
        TrickArea.jsx          # Central trick display
        BidPanel.jsx           # Bid selection UI
        PlayerSeat.jsx         # Player info, turn indicator, timer
        Card.jsx               # Individual card rendering
        TeamPicker.jsx         # Lobby team assignment UI
        GameSettingsPanel.jsx  # Settings configuration
        RoundSummaryModal.jsx  # End-of-round score breakdown
        GameOverModal.jsx      # Final results and replay
        RulesModal.jsx         # How to Play (11 sections)
        LeaderboardModal.jsx   # Stats and rankings
        RoomBrowser.jsx        # Browse available rooms
        Chat.jsx               # In-room chat
        SettingsModal.jsx      # User preferences
        SetupScreen.jsx        # First-time setup
        CardSortPicker.jsx     # Card sort preference
        TableColorPicker.jsx   # Table color preference
        ErrorToast.jsx         # Error notification
      context/
        GameContext.jsx         # Game state reducer + socket listeners
        SocketContext.jsx       # Socket.io connection
        AuthContext.jsx         # Google OAuth user state
        PreferencesContext.jsx  # User preferences
      screens/
        JoinScreen.jsx         # Create/join/browse rooms
        LobbyScreen.jsx        # Pre-game team setup
        GameScreen.jsx         # Main game UI (4p grid + Np polygon)
      constants.js             # Client-side scoring constants
      modes.js                 # Layout positioning utilities
      styles/
        app.css                # Global styles, join screen, modals
        lobby.css              # Lobby-specific styles
        game.css               # Game table, seats, tricks
        cards.css              # Card rendering, hand fan
  server/
    index.js                   # Express + Passport + Socket.io setup
    socketHandlers.js          # All socket event handlers
    lobby.js                   # Room management, team assignment, bots
    botAI.js                   # Bot card play + re-exports bidding
    afkManager.js              # AFK detection and auto-play
    game/
      GameState.js             # Core game state machine
      modes.js                 # Mode configs (3-8 players)
      modeHelpers.js           # Team lookup utilities
      deck.js                  # Deck creation, shuffle, deal
      tricks.js                # Trick validation and winner
      scoring.js               # Round scoring engine
      constants.js             # Game constants
      preferences.js           # Card sort parsing and validation
    ai/
      bidding.js               # Bid evaluation and desperation
      strategy.js              # Set/duck disposition engine
      memory.js                # Card tracking and void detection
      helpers.js               # Card selection utilities
    db/
      index.js                 # PostgreSQL pool and schema init
      schema.sql               # Database schema
      stats.js                 # Stats and leaderboard queries
    tests/
      game.test.js             # Core game logic tests (110 tests)
      coverage.test.js         # Extended coverage tests (125 tests)
```

## Testing

Run all tests:

```bash
npm test
```

This runs both test files using Node.js built-in test runner:
- `server/tests/game.test.js` — Core game logic (110 tests)
- `server/tests/coverage.test.js` — Extended coverage (125 tests)

**Total: 235 tests** covering:

| Area | Tests | File |
|------|-------|------|
| Constants & modes | 23 | game.test.js |
| Deck creation & dealing | 9 | game.test.js |
| Mode helpers | 5 | game.test.js |
| Trick validation & winner | 14 | game.test.js |
| Scoring (all modes) | 21 | game.test.js |
| Spoiler scoring | 5 | game.test.js |
| Seating arrangement | 5 | game.test.js |
| GameState (4p + Np) | 22 | game.test.js |
| Game settings | 3 | game.test.js |
| N-team scoring | 6 | game.test.js |
| Lobby management | 35 | coverage.test.js |
| Preferences | 13 | coverage.test.js |
| AI helpers | 15 | coverage.test.js |
| GameState edge cases | 12 | coverage.test.js |
| Scoring edge cases | 13 | coverage.test.js |
| Trick edge cases | 5 | coverage.test.js |
| Bot bidding | 10 | coverage.test.js |
| Deck edge cases | 5 | coverage.test.js |
| Round integrity | 4 | coverage.test.js |
| Pause & resume | 5 | coverage.test.js |

Tests use the Node.js built-in `node:test` module — no additional test framework required.

### Writing Tests

Tests are pure unit tests against server-side modules. Example pattern:

```javascript
import { describe, it } from 'node:test';
import assert from 'node:assert/strict';
import { scoreRound } from '../game/scoring.js';

describe('Scoring', () => {
  it('scores made bid correctly', () => {
    const result = scoreRound(players, bids, tricks, scores, books, settings, blindNil, mode, lookup);
    assert.equal(result.team1.roundScore, 70);
  });
});
```

Game simulation tests use `makeTestPlayers(n)` to create properly seated players and `placeBotBid(game)` to use real AI bidding.

## Key Design Decisions

### Server-Authoritative

All game logic runs on the server. The client validates moves locally for UI responsiveness but the server is the source of truth. This prevents cheating and ensures consistency.

### Socket-Based Communication

All game events use Socket.io rather than REST. This enables real-time updates, efficient broadcasting to rooms, and built-in reconnection handling.

### Dynamic Team System

Rather than hardcoding 2-team logic, the team system uses a dynamic lookup (`buildTeamLookup`) that works with any number of teams. This made 3-8 player support straightforward.

### Bot AI Modularity

Bot logic is split into focused modules (bidding, play, strategy, memory) rather than one monolith. Each module has a clear API and can be tuned independently.

## Contributing

This project is licensed under Apache 2.0. Contributions welcome!

1. Fork the repository
2. Create a feature branch
3. Write tests for new functionality
4. Ensure `npm test` passes (235+ tests)
5. Ensure `npm run build` succeeds
6. Submit a pull request
