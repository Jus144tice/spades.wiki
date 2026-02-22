# Game Modes

Spades supports 3-8 players with different team structures, deck compositions, and seating layouts for each mode.

## Mode Summary

| Mode | Teams | Deck Size | Cards/Player | Mega Cards | Layout |
|------|-------|-----------|-------------|------------|--------|
| 3p | 3 solo | 39 | 13 | 0 | Polygon |
| 4p | 2 × 2 | 52 | 13 | 0 | Grid |
| 5p | 2 × 2 + spoiler | 65 | 13 | 13 | Hexagon |
| 6p | 3 × 2 | 78 | 13 | 26 | Hexagon |
| 7p | 3 × 2 + spoiler | 91 | 13 | 39 | Octagon |
| 8p | 4 × 2 | 104 | 13 | 52 | Octagon |

Every mode deals **13 cards per player** and plays **13 tricks per round**.

## 3 Players — Solo

Three solo players, each on their own team. No partners. 13 cards from a reduced 39-card deck (lowest 13 cards removed — all 2s, all 3s, and one 4).

Scoring is individual — each player bids and scores independently.

## 4 Players — Classic

The standard Spades experience. 2 teams of 2, partners sit across from each other. Standard 52-card deck, 13 cards each.

## 5 Players — Spoiler

2 teams of 2 plus 1 solo **spoiler** player. 65 cards (52 standard + 13 mega cards).

The spoiler is a high-risk, high-reward position:
- **Double bid scoring:** Made bids earn 2× points (+20 per trick instead of +10). Missed bids lose 2×.
- **Double nil bonus:** Successful nil earns +200.
- **No nil penalty:** Failed nil costs 0 points (getting a 0 for the round is punishment enough with no partner to help).
- **Overtricks are NOT doubled** — books accumulate normally.
- **Same win target** as everyone else.

Seating uses a **hexagonal layout** (6 positions) so partners sit directly across. The spoiler occupies one position and the seat opposite them is empty.

## 6 Players

3 teams of 2. 78 cards (52 standard + 26 mega). Partners sit across in a hexagonal layout.

## 7 Players — Spoiler

3 teams of 2 plus 1 spoiler. 91 cards (52 standard + 39 mega). Same spoiler rules as 5-player.

Seating uses an **octagonal layout** (8 positions) with the spoiler's opposite seat empty.

## 8 Players

4 teams of 2. 104 cards (52 standard + 52 mega — a full duplicate deck including mega Aces). Partners sit across in an octagonal layout.

This is the only mode where **mega Aces** exist. In all other modes, mega cards go up through Kings only.

## Mega Cards

Mega cards are duplicates of existing cards added to fill out the deck for 5+ players. They're visually distinct (glowing border in the UI).

### How They Rank

A mega card beats the regular card of the same rank but loses to the next rank up:

```
Regular 7 < Mega 7 < Regular 8 < Mega 8 < Regular 9 ...
```

Technically, mega cards get +0.5 to their rank value. So mega 7 = 7.5, which beats regular 7 (7.0) but loses to regular 8 (8.0).

### Which Mega Cards Exist

Cards are added starting from the lowest ranks upward (2, 3, 4, ...), all 4 suits per rank:

| Mode | Mega Cards Added | Ranks Included |
|------|-----------------|----------------|
| 5p | 13 | 2-2-2-2, 3-3-3-3, 4-4-4-4, 5 (S only) |
| 6p | 26 | 2s through 8 (partial) |
| 7p | 39 | 2s through J (partial) |
| 8p | 52 | Full deck (2 through A, all suits) |

5-7 player modes **exclude mega Aces**. 8-player includes them.

## Seating Layout

### 4-Player Grid
Classic arrangement — you at the bottom, partner at the top, opponents on left and right.

### Polygon Layout (5-8 Players)
Players are arranged around a polygon (hexagon or octagon). Partners always sit **directly across** from each other (at the halfway point of the polygon).

For **spoiler modes** (5p, 7p), the polygon has one extra position:
- 5p: 6-position hexagon, 5 players + 1 empty seat (opposite the spoiler)
- 7p: 8-position octagon, 7 players + 1 empty seat (opposite the spoiler)

This ensures partners are always at exactly 180° from each other.
