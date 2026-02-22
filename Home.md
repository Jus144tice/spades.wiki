# Spades — Multiplayer Card Game

A real-time multiplayer Spades card game supporting 3-8 players with smart bot AI, Google OAuth login, and persistent stats.

## Quick Links

- **[Game Rules](Game-Rules)** — Complete rules for classic 4-player Spades and all scoring
- **[Game Modes](Game-Modes)** — 3-8 player mode configurations, team structures, and mega cards
- **[Bot AI](Bot-AI)** — How the bot bidding, card play, and strategy systems work
- **[Architecture](Architecture)** — Server/client structure, game state machine, and socket events
- **[Lobby & Matchmaking](Lobby-and-Matchmaking)** — Room creation, team assignment, bots, pause/resume
- **[Development Guide](Development-Guide)** — Setup, testing, building, and contributing

## Features

- **3-8 player modes** with dynamic team configurations
- **Real-time multiplayer** via Socket.io with reconnection support
- **Smart bot AI** with card memory, partner signaling, and strategic disposition
- **Google OAuth** login with persistent player stats and leaderboards
- **Configurable rules** — win target, book threshold, blind nil, moonshot, 10-trick bonus
- **Room browser** with filtering by mode, status, and rules
- **Mega cards** for 5-8 player modes (extended deck with ranked duplicates)
- **Spoiler role** in 5 and 7-player modes (solo player with 2x scoring)

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Server | Node.js, Express, Socket.io |
| Client | React 18, Vite |
| Auth | Passport.js (Google OAuth 2.0) |
| Database | PostgreSQL |
| Sessions | express-session + connect-pg-simple |
