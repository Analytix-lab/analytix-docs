# Frequently Asked Questions

## How is this different from Polymarket?

Polymarket users bet on outcomes. AnalytiX users stake on analysts. You're investing in forecasting skill, not gambling on events.

## Can anyone become an analyst?

Analyst status is permissioned. Applicants must demonstrate forecasting skill and commit to structured prediction formats. See [ANALYSTS/APPLICATION.md](ANALYSTS/APPLICATION.md) for details.

## How are predictions resolved?

Through decentralized oracles (Pyth, Chainlink) for price data and stake-weighted resolver networks for events. See [ARCHITECTURE/ORACLES.md](ARCHITECTURE/ORACLES.md) for details.

## What happens if an analyst underperforms?

Their credibility score drops, reducing their ability to attract stakes. Severe misconduct triggers slashing. See [ANALYSTS/SLASHING.md](ANALYSTS/SLASHING.md) for details.

## When will the protocol launch?

Testnet Q1 2026, mainnet Q3 2026 pending security audits. See [ROADMAP.md](ROADMAP.md) for the complete timeline.

## How are scores calculated?

Scores combine accuracy (35%), calibration (30%), risk-adjusted performance (25%), and volatility (10%). See [SCORING/OVERVIEW.md](SCORING/OVERVIEW.md) for details.

## Can I verify scores independently?

Yes. All scoring inputs are on-chain or derived from on-chain state. The scoring algorithm is deterministic and fully reproducible. See [ARCHITECTURE/SYSTEM_OVERVIEW.md](ARCHITECTURE/SYSTEM_OVERVIEW.md) for technical details.

## What happens to my stake if an analyst is slashed?

Stakers may lose a portion of their stake if an analyst is slashed for misconduct. The exact amount depends on the severity of the violation. See [ANALYSTS/SLASHING.md](ANALYSTS/SLASHING.md) for details.

## How do I stake on an analyst?

Use the staking API or SDK to prepare a stake transaction, then sign and submit it with your wallet. See [API/REST.md](API/REST.md) and [SDK/JAVASCRIPT.md](SDK/JAVASCRIPT.md) for details.

## What are the fees?

Protocol fees are distributed proportionally to analysts based on their performance and total stakes. See the whitepaper for detailed tokenomics.

## How do disputes work?

Predictions have a 48-hour challenge period. Disputes are resolved through stake-weighted voting or governance. See [GOVERNANCE/DISPUTES.md](GOVERNANCE/DISPUTES.md) for details.

