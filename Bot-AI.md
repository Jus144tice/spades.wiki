# Bot AI

The bot AI system handles bidding, card play, and strategic decision-making. It's designed to play realistic Spades at a competent level across all 3-8 player modes.

## Architecture

The AI is split across four modules:

| Module | File | Purpose |
|--------|------|---------|
| **Bidding** | `server/ai/bidding.js` | Bid evaluation, nil detection, desperation strategy |
| **Card Play** | `server/botAI.js` | Lead and follow decisions for each trick |
| **Strategy** | `server/ai/strategy.js` | Disposition engine (set vs. duck), partner signaling |
| **Memory** | `server/ai/memory.js` | Card tracking, void detection, master card identification |
| **Helpers** | `server/ai/helpers.js` | Card grouping, selection utilities |

## Bidding

The bidding system (`botBid`) evaluates a hand and returns an integer bid (1-13, or 0 for nil).

### Trick Estimation

The bot counts expected tricks from:

1. **Spade tricks** — High spades (A=1.0, K=0.9, Q=0.7 with support, J=0.5 with length). Extra spades beyond 4 add 0.4 each.
2. **Off-suit tricks** — Aces (1.0), A-K combos (1.8), A-K-Q (2.3), lone Kings (0.3-0.5), supported Queens.
3. **Ruffing potential** — Void in a suit with spades available (up to 1.0), singletons (0.5), doubletons (0.2).

### Player Count Scaling

Raw trick estimates are multiplied by a scaling factor based on player count:

| Players | Scale | Rationale |
|---------|-------|-----------|
| 3 | 1.05 | Fewer opponents, tricks more reliable |
| 4 | 1.00 | Baseline |
| 5 | 0.88 | More opponents to trump your leads |
| 6 | 0.80 | Off-suit aces frequently get ruffed |
| 7 | 0.73 | Significant ruffing competition |
| 8 | 0.68 | Leading non-trump almost never holds |

### Bid Adjustments

After the base estimate:

- **Partner nil cover:** If partner bid nil, bid at least 3 (and add 1) to protect them.
- **Combined team trim:** If team total > 10, reduce by 1 to avoid overbidding.
- **Total bid awareness (5-8p):** If all known bids exceed 15, trim conservatively.
- **Desperation adjustments:** When opponents are about to win, switch to aggressive set strategy.
- **"Go for it" stretch:** When behind but not desperate, opportunistically stretch for nil, 10-trick bonus, or set.

### Nil Evaluation

The bot considers bidding nil when:
- No off-suit Aces
- Highest spade is below Queen (or below Jack with 3+ spades)
- Fewer than 2 high cards (Q/K/A)
- At least 6 low cards (7 or below)
- Partner can cover (bid >= 3)

Under desperation, thresholds are relaxed significantly.

### Blind Nil

Only considered as the second bidder on the team when:
- Setting is enabled and it's round 2+
- Partner bid 4+ (can cover)
- Team is significantly behind (150+ point deficit or opponent near winning)

The decision is probabilistic — higher deficit and opponent proximity to winning increase the probability.

## Card Play

The card play engine (`botPlayCard`) handles two main scenarios: **leading** and **following**.

### Context Awareness

Before every play, the bot evaluates:
- **Disposition** — A spectrum from -3 (hard duck / avoid tricks) to +3 (hard set / take tricks). Based on books remaining, bid progress, and partner state.
- **Card memory** — All played cards are tracked. The bot knows which cards are still outstanding per suit and which opponents are void in which suits.
- **Partner state** — Whether partner bid nil, whether partner needs help making bid.

### Leading

The lead decision tree (simplified):

1. **If bot bid nil** → Lead lowest card from longest suit (dump cards safely)
2. **If partner bid nil** → Lead cards that protect partner's nil (draw out high cards from opponents)
3. **If opponent bid nil** → Lead to bust their nil (force them to win tricks)
4. **If team needs more tricks** → Lead guaranteed winners (master cards), then try to establish long suits
5. **If team has made bid** → Lead based on disposition:
   - **Set mode** (+1 to +3): Lead aggressively to deny opponents tricks
   - **Duck mode** (-1 to -3): Lead low to dump potential winners
   - **Neutral** (0): Lead from short suits, shed middle cards

### Following

When following suit or discarding:

1. **If bot bid nil** → Play lowest card that won't win the trick
2. **If partner bid nil** → Win trick if partner is currently winning (protect their nil)
3. **If opponent bid nil** → Force tricks on the nil player
4. **Normal follow** → Win if team needs tricks, duck if team is over-tricking
5. **Void in led suit** → Trump strategically or discard based on disposition

### Partner Signaling

The bot reads and sends implicit signals through card play:
- **Leading top of a short suit** signals strength in that suit
- **Following with high cards** when partner leads signals ability to support
- **Discarding from specific suits** reveals void information to partner

## Strategy Engine

### Disposition (`calculateDisposition`)

Returns a value from -3 to +3 indicating how aggressively the bot should play:

| Value | Mode | Behavior |
|-------|------|----------|
| +2 to +3 | Hard set | Take every trick possible, deny opponents |
| +1 to +2 | Soft set | Win when possible, shed low cards |
| -1 to +1 | Neutral | Play naturally, shed middle cards |
| -2 to -1 | Soft duck | Avoid winning, shed high-ish cards |
| -3 to -2 | Hard duck | Dump all potential winners |

Factors that influence disposition:
- How many tricks team still needs vs. tricks remaining
- How many books the team has accumulated (closer to penalty = more duck)
- Whether opponents are close to winning (shift toward set)

### Desperation Context

When opponents are projected to reach the win target this round, the bot enters desperation mode:
- **Set strategy** — Bid to deny opponents their tricks
- **10-trick stretch** — If close to 10, stretch for the +50 bonus
- **Book-set** — If opponents are near book penalty threshold, bid low to push books on them
- **Aggressive fallback** — Don't trim bids for overbidding, maximize own score

## Card Memory

The memory system (`buildCardMemory`) tracks:

- **Outstanding cards per suit** — Which cards haven't been played yet
- **Suit counts remaining** — How many unknown cards of each suit exist
- **Opponent void tracking** — If an opponent didn't follow suit, they're marked void
- **Master card detection** — A card is "master" if no higher card of that suit remains in play

This information drives decisions like:
- Whether an Ace is guaranteed to win (master) or might get trumped
- Whether leading a suit risks being ruffed by a known-void opponent
- How safe it is to lead from a particular suit
