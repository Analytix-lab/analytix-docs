# Scoring System

The AnalytiX scoring system evaluates analysts across multiple dimensions to produce a comprehensive credibility score.

## Credibility Score Formula

The overall credibility score is calculated as:

```
Credibility = (Accuracy × 0.35) + (Calibration × 0.30) + (RiskAdj × 0.25) - (Volatility × 0.10)
```

## Core Components

### Raw Accuracy

Percentage of resolved predictions that were correct.

```
Accuracy = (Correct Predictions / Total Resolved) × 100
```

See [ACCURACY.md](ACCURACY.md) for detailed methodology.

### Confidence Calibration

Measures how well stated confidence matches actual outcomes. A well-calibrated analyst with 70% confidence should be correct ~70% of the time.

```
Calibration = 100 - Σ|Expected% - Actual%| / buckets
```

Overconfident predictions are penalized heavily.

See [CALIBRATION.md](CALIBRATION.md) for detailed methodology.

### Volatility Index

Standard deviation of performance over rolling windows. High volatility indicates inconsistent performance.

Lower volatility = more reliable analyst.

See [VOLATILITY.md](VOLATILITY.md) for detailed methodology.

### Risk-Adjusted Score

Accuracy weighted by prediction difficulty and time horizon. Easy predictions contribute less than difficult, long-term forecasts.

See [RISK_ADJUSTED.md](RISK_ADJUSTED.md) for detailed methodology.

### Anti-Spam Penalty

Analysts who post excessive low-quality predictions face score dampening. Quality over quantity is enforced algorithmically.

See [ANTI_SPAM.md](ANTI_SPAM.md) for detailed methodology.

## Score Updates

Scores are recomputed every 6 hours and committed to a Merkle tree. Any party can independently verify by re-running the deterministic algorithm.

## Score Verification

All scoring inputs are on-chain or derived from on-chain state, making the scoring engine deterministic and fully reproducible. Each score computation includes:

- `computation_hash`: SHA256 of inputs
- `merkle_root`: Proof of prediction set
- `computed_at`: Unix timestamp

See [ARCHITECTURE/SYSTEM_OVERVIEW.md](../ARCHITECTURE/SYSTEM_OVERVIEW.md) for technical details.

