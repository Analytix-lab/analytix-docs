# AnalytiX Protocol Whitepaper

**Version 1.0 | December 2025**

## Abstract

AnalytiX introduces a paradigm shift in prediction markets: instead of betting on outcomes, users stake on **analysts**. This creates a market for forecasting skill rather than gambling, aligning incentives toward research quality and transparent credibility scoring.

## 1. The Problem with Outcome-Based Markets

Traditional prediction markets suffer from fundamental flaws:

- **Noise dominance:** Most participants are gambling, not forecasting. Signal is drowned out.
- **No skill accumulation:** Winners of individual bets don't build reputational capital.
- **Manipulation vectors:** Large capital can move markets without information advantage.
- **No research incentive:** Deep analysis has no direct monetization path.

## 2. Analyst-Based Market Theory

AnalytiX inverts the model. Instead of betting on "Will BTC hit $100K?", users allocate capital to analysts with proven track records. Key principles:

### Skill Accumulation
Analysts build credibility over time through consistent, calibrated predictions.

### Transparent Scoring
All metrics are computed on-chain with verifiable resolution sources.

### Capital Allocation
Users stake based on analyst quality, creating a meritocratic market.

### Research Monetization
Good analysts attract stakes and earn protocol fees proportionally.

## 3. Scoring System Architecture

The credibility score combines multiple factors into a single metric:

```
Credibility = (Accuracy × 0.35) + (Calibration × 0.30) + (RiskAdj × 0.25) - (Volatility × 0.10)
```

See the [Scoring System](SCORING/OVERVIEW.md) section for detailed methodology.

## 4. Oracle & Resolution

Predictions resolve through a multi-source oracle system:

- **Price data:** Pyth, Chainlink, CoinGecko aggregation
- **Event outcomes:** Decentralized resolver network with stake-weighted voting
- **Disputes:** 48-hour challenge period with bond requirements

See [ARCHITECTURE/ORACLES.md](ARCHITECTURE/ORACLES.md) for detailed oracle documentation.

## 5. Roadmap

- **Q1 2026** - Testnet Launch: Core protocol, analyst onboarding, prediction creation
- **Q2 2026** - Security Audits: Multiple independent audits, bug bounty program
- **Q3 2026** - Mainnet Launch: Full protocol deployment on Solana mainnet
- **Q4 2026** - Advanced Features: Reputation derivatives, research vaults, API access

See [ROADMAP.md](ROADMAP.md) for the complete project roadmap.

