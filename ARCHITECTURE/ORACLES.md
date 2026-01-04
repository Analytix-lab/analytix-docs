# Oracle System

## Overview

Oracles bridge the gap between on-chain smart contracts and off-chain data sources. AnalytiX uses a multi-source oracle system for reliable and accurate prediction resolution.

## Oracle Architecture

```
┌─────────────────────────────────────────────────────────┐
│                    PREDICTION                            │
│                  (Needs Resolution)                      │
└──────────────────────┬───────────────────────────────────┘
                       │
                       ▼
┌─────────────────────────────────────────────────────────┐
│              ORACLE AGGREGATOR                           │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐             │
│  │  Pyth    │  │ Chainlink│  │ Custom   │             │
│  │  Feeds   │  │  Feeds   │  │ Resolvers│             │
│  └──────────┘  └──────────┘  └──────────┘             │
└──────────────────────┬───────────────────────────────────┘
                       │
                       ▼
┌─────────────────────────────────────────────────────────┐
│              RESOLUTION RESULT                           │
│         (Committed to Blockchain)                        │
└─────────────────────────────────────────────────────────┘
```

## Data Sources

### Primary Sources

**Price Data:**
- **Pyth Network:** High-frequency price feeds for crypto assets
- **Chainlink:** Decentralized price oracles
- **CoinGecko:** Aggregated price data

**Event Outcomes:**
- **Decentralized Resolver Network:** Stake-weighted voting for event resolution
- **Trusted Data Providers:** Verified external data sources

### Backup Sources

- Multiple oracle providers for redundancy
- Fallback mechanisms if primary sources fail
- Manual resolution as last resort

## Oracle Types

### Price Oracles

For price-based predictions (e.g., "BTC will be above $100K"):

- **Source:** Pyth, Chainlink, CoinGecko
- **Aggregation:** Time-weighted average price (TWAP) over resolution window
- **Update Frequency:** Real-time (every few seconds for Pyth)

### Event Oracles

For event-based predictions (e.g., "Will X event occur?"):

- **Source:** Decentralized resolver network
- **Mechanism:** Stake-weighted voting
- **Dispute Period:** 48 hours for challenges

### Outcome Oracles

For complex outcomes requiring interpretation:

- **Source:** Multi-source aggregation
- **Validation:** Multiple independent resolvers
- **Consensus:** Majority agreement required

## Oracle Aggregation

### Multi-Source Aggregation

When multiple oracle sources are available:

1. **Collect data** from all sources
2. **Validate** data consistency
3. **Aggregate** using weighted average or median
4. **Apply TWAP** over resolution window to prevent manipulation
5. **Commit** final result to blockchain

### Weighting

Oracle sources are weighted by:
- **Reliability:** Historical accuracy
- **Uptime:** Availability and consistency
- **Stake:** Economic security

## Security

### Manipulation Prevention

- **TWAP:** Time-weighted averages prevent flash manipulation
- **Multiple Sources:** Requires collusion across multiple oracles
- **Dispute Mechanism:** 48-hour challenge period
- **Bond Requirements:** Challengers must post bonds

### Oracle Attacks

**Mitigations:**
- Multi-source aggregation reduces single point of failure
- Stake-weighted voting requires significant capital to manipulate
- Dispute mechanism allows community to challenge incorrect resolutions

## Decentralization

### Resolver Network

Event outcomes are resolved by a decentralized network of resolvers:

- **Stake-Weighted Voting:** Resolvers vote with their stake
- **Incentives:** Correct resolvers earn rewards
- **Penalties:** Incorrect resolvers face slashing

### Governance

Oracle parameters are governed by:
- **Source Selection:** Which oracles to use
- **Weighting:** How to weight different sources
- **Dispute Resolution:** How to handle disputes

## Update Frequency

- **Price Data:** Real-time (every few seconds)
- **Event Outcomes:** On-demand (when prediction deadline arrives)
- **Score Updates:** Every 6 hours (scheduled)

## Dispute Resolution

### Challenge Period

48-hour window after resolution for challenges:

1. **Challenge Submission:** Challenger posts bond
2. **Review Period:** Community reviews challenge
3. **Voting:** Stake-weighted vote on challenge
4. **Resolution:** Either uphold or overturn original resolution
5. **Bond Distribution:** Winners receive bonds from losers

See [GOVERNANCE/DISPUTES.md](../GOVERNANCE/DISPUTES.md) for detailed dispute resolution.
