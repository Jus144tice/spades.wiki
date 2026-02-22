# Game Rules

## Overview

Spades is a trick-taking card game where spades are always trump. Players bid the number of tricks they expect to take, then play 13 tricks per round. Points are scored based on whether you make or miss your bid.

## Card Ranking

Within any suit, cards rank from highest to lowest:

**A > K > Q > J > 10 > 9 > 8 > 7 > 6 > 5 > 4 > 3 > 2**

Spades are trump — any spade beats any non-spade card.

### Mega Cards (5-8 Player Modes)

In modes with 5+ players, **mega cards** are added to the deck. A mega card of a given rank slots in between the regular card of that rank and the next rank up:

- Mega 7 beats regular 7
- Mega 7 loses to regular 8
- Think of mega cards as "half-ranks"

Mega cards follow the same suit rules as regular cards. See [Game Modes](Game-Modes) for details on which mega cards are used.

## Phases of Play

### 1. Bidding

Starting left of the dealer and going clockwise, each player bids the number of tricks they expect to take (0–13).

- **Nil bid (0):** You're betting you won't take any tricks. Worth a +100 bonus if successful, -100 penalty if you take even one trick.
- **Blind nil:** Bid nil before looking at your cards. Worth +200/-200. Only available if the host enables it.
- **Team bids combine:** In team modes, partners' bids are added together. The team needs to take at least that many tricks combined.

### 2. Playing Tricks

The player left of the dealer leads the first trick. On each trick:

1. The **leader** plays any card (except spades, unless spades have been broken or they have only spades)
2. Other players must **follow suit** if they can
3. If void in the led suit, they may play **any card** (including a spade to trump)
4. Playing a spade on a non-spade trick **breaks spades**, allowing spades to be led afterward

The **highest card of the led suit** wins the trick, unless a spade was played — then the **highest spade** wins. The trick winner leads the next trick.

### 3. Scoring

After all 13 tricks are played:

#### Made Bid
If your team took **at least** as many tricks as bid:
- **Bid × 10 points** for the bid portion
- **+1 point per overtrick** (called "books")

Example: Bid 6, took 8 → 60 + 2 = 62 points

#### Missed Bid (Set)
If your team took **fewer** tricks than bid:
- **-(Bid × 10) points**

Example: Bid 7, took 5 → -70 points

#### Nil Scoring
- **Successful nil:** +100 points (team still scores their non-nil bid separately)
- **Failed nil:** -100 points. The tricks taken by the nil player count toward the partner's bid.
- **Blind nil success:** +200 points
- **Blind nil failure:** -200 points

#### Books Penalty
Overtricks accumulate across rounds. When a team reaches the **book threshold** (default 10), they lose **100 points** and the count resets.

Example: 7 books from previous rounds + 4 this round = 11 → penalty triggered, reset to 1 book.

#### 10-Trick Bonus
If enabled, when a team **bids 10 or more combined** and **makes the bid**, they earn an extra **+50 points**.

#### Moonshot
If enabled, when a team **bids all 13 tricks combined** and **takes all 13**, they win the game instantly regardless of score.

## Winning

The first team to reach the **win target** (default 500) wins. If multiple teams cross the target in the same round, the highest score wins. If tied, play another round.

## Configurable Settings

| Setting | Default | Range | Description |
|---------|---------|-------|-------------|
| Win Target | 500 | 100–1000 | Score needed to win |
| Book Threshold | 10 | 5–15 | Overtricks before -100 penalty |
| Blind Nil | Off | On/Off | Allow blind nil bids |
| Moonshot | On | On/Off | Bid-all-13-and-take-all instant win |
| 10-Trick Bonus | On | On/Off | +50 bonus for bidding and making 10+ |
