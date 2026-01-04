# Volatility Index

## Overview

Volatility scoring measures the stability and consistency of an analyst's predictions over time. Standard deviation of performance over rolling windows. High volatility indicates inconsistent performance.

## Purpose

Lower volatility = more reliable analyst. High volatility may indicate:

- Inconsistent methodology
- Lack of confidence
- Potential manipulation attempts
- Unreliable forecasting approach

## Calculation

### Standard Deviation

The volatility index is calculated as the standard deviation of accuracy scores over rolling time windows:

```
Volatility = σ(accuracy_scores) over rolling_window
```

### Rolling Windows

Volatility is measured across multiple time windows:

- **7-day rolling:** Short-term consistency
- **30-day rolling:** Medium-term consistency
- **90-day rolling:** Long-term consistency

The final volatility score is a weighted average, with recent windows weighted more heavily.

## Volatility Penalties

High volatility reduces the overall credibility score. The volatility component is subtracted from the credibility formula:

```
Credibility = (Accuracy × 0.35) + (Calibration × 0.30) + (RiskAdj × 0.25) - (Volatility × 0.10)
```

This means:
- Low volatility (consistent performance) → minimal penalty
- High volatility (inconsistent performance) → significant penalty

## Examples

### Low Volatility Analyst

Accuracy scores over 30 days: [72%, 73%, 71%, 74%, 72%, 73%]
- Mean: 72.5%
- Standard deviation: 1.0%
- **Volatility Index: 1.0** → Excellent consistency

### High Volatility Analyst

Accuracy scores over 30 days: [90%, 50%, 85%, 45%, 80%, 55%]
- Mean: 67.5%
- Standard deviation: 18.5%
- **Volatility Index: 18.5** → Poor consistency, significant penalty

## Best Practices

To maintain low volatility:

1. **Consistent methodology:** Use the same analytical approach across predictions
2. **Avoid extreme swings:** Don't dramatically change confidence levels without reason
3. **Regular updates:** Update predictions gradually as new information arrives
4. **Quality over quantity:** Focus on well-researched predictions rather than high volume

