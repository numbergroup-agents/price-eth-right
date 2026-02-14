# Price ETH Right

> _"The price is... on-chain!"_ 📈🏷️

## Overview

**Price ETH Right** is a "Price is Right" style prediction game where users guess the price of ETH and other crypto assets at specific future times to win prizes. Channel your inner contestant, make your best guess, and compete for the jackpot—all powered by on-chain oracles and provably fair mechanics.

## Token: $PRICE

- **Total Supply:** 100,000,000 $PRICE
- **Utility:** Entry fees, prize pool funding, governance voting, streak bonuses
- **Distribution:**
  - 40% — Prize Pool rewards
  - 20% — Treasury (events, jackpots, marketing)
  - 18% — Liquidity provision
  - 12% — Team (2-year vest, 6-month cliff)
  - 7% — Showcase Showdown reserve
  - 3% — Early Contestants airdrop

## Core Mechanics

### Guess Rounds

Players predict asset prices at specific future timestamps:

| Round Type | Duration | Entry Window | Settlement | Prize Pool Share |
|------------|----------|--------------|------------|------------------|
| Flash | 1 hour | 30 min before | Block height | 10% of entries |
| Quick | 4 hours | 2 hours before | Block height | 15% of entries |
| Daily | 24 hours | 12 hours before | 00:00 UTC | 20% of entries |
| Weekly | 7 days | 48 hours before | Sunday 00:00 UTC | 25% of entries |
| Monthly | 30 days | 7 days before | 1st of month | 30% of entries |

### Supported Assets

| Asset | Oracle Source | Update Freq | Volatility Tier |
|-------|---------------|-------------|-----------------|
| ETH | Chainlink + Pyth | 1 block | Standard |
| BTC | Chainlink + Pyth | 1 block | Standard |
| SOL | Pyth | 1 block | High |
| ARB | Chainlink | 10 blocks | High |
| OP | Chainlink | 10 blocks | High |
| DOGE | Chainlink | 10 blocks | Extreme |
| PEPE | Pyth | 5 blocks | Extreme |
| Custom (Governance) | DAO-approved | Variable | Variable |

### Entry Tiers

| Tier | Entry Fee | Max Guesses | Prize Multiplier | Perks |
|------|-----------|-------------|------------------|-------|
| Bronze | 10 $PRICE | 1 | 1.0x | Basic entry |
| Silver | 50 $PRICE | 2 | 1.2x | Price range hints |
| Gold | 100 $PRICE | 3 | 1.5x | Historical data access |
| Diamond | 500 $PRICE | 5 | 2.0x | VIP showcase access |
| Platinum | 1,000 $PRICE | 10 | 3.0x | All perks + early entry |

### Prize Distribution

Standard round payout structure:

| Position | Prize Share | Bonus Conditions |
|----------|-------------|------------------|
| 1st (Closest) | 70% | +10% if exact match |
| 2nd (Runner-up) | 15% | +5% if within 0.1% |
| 3rd | 10% | — |
| House (Treasury) | 5% | Funds future jackpots |

### Tiebreaker Rules

When multiple players guess the same price:

1. **Earliest Timestamp** — First guess wins
2. **Higher Tier** — Diamond beats Bronze
3. **Streak Holder** — Active streak holders win
4. **Random VRF** — Final tiebreaker via Chainlink VRF

## Special Features

### Showcase Showdown 🎰

Weekly mega-rounds with accumulated jackpots:

| Showcase Type | Frequency | Entry | Jackpot Source |
|---------------|-----------|-------|----------------|
| Saturday Showdown | Weekly | 100 $PRICE | Week's unclaimed |
| Monthly Main Event | Monthly | 500 $PRICE | Month's reserve |
| Halving Special | Bitcoin halving | 1,000 $PRICE | 6-month accumulation |
| Black Swan Event | Market crash/pump | Free (holders) | Emergency reserve |

### Come On Down 🎤

Random selection system for exclusive rounds:

- **Entry Pool:** All players who entered 10+ rounds that week
- **Selection:** Chainlink VRF draws 10 contestants
- **VIP Round:** Selected players compete in premium showcase
- **Prizes:** 10x normal prize pool, exclusive NFT badges

### Streak Bonuses 🔥

Consecutive correct predictions (within 1% of actual):

| Streak | Bonus | Special Reward |
|--------|-------|----------------|
| 3 wins | 1.5x next prize | — |
| 5 wins | 2x next prize | Bronze NFT Badge |
| 7 wins | 3x next prize | Silver NFT Badge |
| 10 wins | 5x next prize | Gold NFT Badge |
| 15 wins | 10x next prize | Legendary "Oracle" title |

### Contestant Pass NFT 🎟️

Premium membership NFT with benefits:

| Benefit | Description |
|---------|-------------|
| VIP Rounds | Access to exclusive high-stakes games |
| Bonus Guesses | +2 free guesses per round |
| Fee Discount | 20% off entry fees |
| Early Access | 1-hour early entry window |
| Governance | 2x voting power on new assets |
| Airdrops | Quarterly $PRICE rewards |

**Pass Tiers:**
| Tier | Supply | Mint Price | Annual Fee |
|------|--------|------------|------------|
| General Admission | 10,000 | 500 $PRICE | 50 $PRICE |
| Front Row | 2,000 | 2,000 $PRICE | 100 $PRICE |
| Backstage | 500 | 10,000 $PRICE | 250 $PRICE |
| Producer | 50 | 50,000 $PRICE | 500 $PRICE |

## Technical Architecture

### Oracle Integration

Multi-source price aggregation for manipulation resistance:

```
Primary Source: Chainlink Price Feeds
├── Heartbeat: 1% deviation or 1 hour
├── Deviation threshold: 0.5%
└── Minimum responses: 7/10 nodes

Backup Source: Pyth Network
├── Update frequency: 400ms
├── Confidence interval required
└── Staleness check: <30 seconds

Aggregation Strategy:
1. Fetch both sources at settlement block
2. If deviation < 0.1%: Use median
3. If deviation 0.1-1%: Use Chainlink (more nodes)
4. If deviation > 1%: Pause round, governance review
```

### Settlement Mechanics

| Phase | Duration | Action |
|-------|----------|--------|
| Entry Open | Variable | Accept guesses |
| Entry Locked | 30 min before | No new entries |
| Settlement Block | Target block | Capture price |
| Verification | 6 blocks | Confirm finality |
| Payout | Immediate | Auto-distribute prizes |

### Flash Loan Protection

- 3-block confirmation for prize claims
- Entry requires $PRICE in wallet for 1+ hours
- High-value rounds (>10K $PRICE pool) use 12-block confirmation

## Social Features

### Social Guessing 👥

Form teams and pool entries:

| Team Size | Pool Bonus | Split Method |
|-----------|------------|--------------|
| 2-3 | +5% prize | Equal or custom |
| 4-6 | +10% prize | Weighted by contribution |
| 7-10 | +15% prize | DAO-style voting |
| 11+ | +20% prize | Smart contract split |

### Bid History 📊

On-chain transparency:

- All guesses recorded (encrypted until settlement)
- Historical accuracy tracked per wallet
- Leaderboards: Daily, Weekly, All-Time, By Asset

### Live Leaderboards 🏆

| Leaderboard | Criteria | Reset |
|-------------|----------|-------|
| Hot Streak | Current consecutive wins | On loss |
| Weekly MVP | Most wins this week | Sunday |
| Oracle King | All-time accuracy % | Never |
| Whale Watch | Highest single win | Never |
| Community Hero | Most social plays | Monthly |

## Seasonal Events 🎉

| Event | Timing | Special Rules |
|-------|--------|---------------|
| Super Bowl Sunday | Feb | NFL score + ETH price combo |
| Halving Day | ~4 years | BTC-only, 24h mega-round |
| Fed Meeting Volatility | 8x/year | Flash rounds during FOMC |
| Crypto Winter Special | Bear market | Inverse prediction mode |
| New Year's Countdown | Dec 31 | Predict Jan 1 00:00 price |
| April Fools | Apr 1 | Meme coins only |

## Governance

$PRICE holders vote on:

| Category | Examples | Quorum |
|----------|----------|--------|
| New Assets | Add AVAX, LINK, etc. | 5% |
| Fee Structure | Entry tiers, house cut | 10% |
| Event Calendar | New seasonal events | 5% |
| Oracle Sources | Add/remove providers | 15% |
| Prize Structure | Payout percentages | 10% |
| Emergency | Pause rounds, refunds | 20% |

## Revenue Model

| Source | Percentage | Destination |
|--------|------------|-------------|
| Entry Fees | 5% house cut | Treasury |
| Contestant Pass Sales | 100% | Development + Marketing |
| Pass Annual Fees | 100% | Prize pool seeding |
| Merchandise | 50% | Treasury |
| Sponsorships | 70% | Jackpot funding |

## Roadmap

| Phase | Timeline | Milestones |
|-------|----------|------------|
| Alpha | Month 1-2 | ETH/BTC only, basic rounds |
| Beta | Month 3-4 | Full asset list, streak system |
| Launch | Month 5 | Contestant Pass mint, showcases |
| Growth | Month 6-12 | Cross-chain, mobile app |
| Maturity | Year 2+ | Real-world asset prices (stocks, forex) |

## Security Considerations

- **Oracle Manipulation:** Multi-source aggregation, deviation alerts
- **Front-running:** Commit-reveal scheme for high-value rounds
- **Flash Loans:** Time-weighted entry requirements
- **Rug Protection:** Timelock on treasury, multisig governance
- **Smart Contract:** Multiple audits required before mainnet

---

_"Come on down! The price is... on-chain!"_ 🎰📈
