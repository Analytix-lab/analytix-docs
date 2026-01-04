# Risk-Adjusted Score

## Overview

Risk-adjusted scoring evaluates accuracy weighted by prediction difficulty and time horizon. Easy predictions contribute less than difficult, long-term forecasts.

## Purpose

This metric prevents analysts from gaming the system by only making easy, obvious predictions. It rewards analysts who take on challenging predictions and succeed.

## Calculation

### Difficulty Weighting

Each prediction is assigned a difficulty score based on:

1. **Time horizon:** Longer-term predictions are more difficult
   - < 1 week: 0.5x weight
   - 1 week - 1 month: 1.0x weight
   - 1-3 months: 1.5x weight
   - 3-6 months: 2.0x weight
   - > 6 months: 2.5x weight

2. **Market conditions:** Predictions made during volatile periods are weighted more heavily

3. **Asset volatility:** Predictions on more volatile assets are weighted more heavily

4. **Confidence level:** Higher confidence predictions carry more weight (and risk)

### Risk-Adjusted Accuracy

```
Risk-Adjusted Score = Σ(accuracy × difficulty_weight) / Σ(difficulty_weight)
```

## Examples

### Example 1: Easy vs. Hard Predictions

**Analyst A** makes 10 easy predictions (1-week horizon, high confidence):
- All correct
- Raw accuracy: 100%
- Risk-adjusted: 100% × 0.5 = **50%**

**Analyst B** makes 10 difficult predictions (6-month horizon, moderate confidence):
- 8 correct
- Raw accuracy: 80%
- Risk-adjusted: 80% × 2.5 = **200%**

Analyst B has a higher risk-adjusted score despite lower raw accuracy.

### Example 2: Mixed Portfolio

An analyst makes predictions across different difficulty levels:

| Prediction | Difficulty | Outcome | Weighted Score |
|------------|------------|---------|----------------|
| BTC 1-week | 0.5x | Correct | 0.5 |
| ETH 3-month | 2.0x | Correct | 2.0 |
| SOL 6-month | 2.5x | Incorrect | 0.0 |
| BTC 1-month | 1.0x | Correct | 1.0 |

Total weighted: 3.5 / 6.0 = **58.3% risk-adjusted score**

## Integration with Credibility Score

Risk-adjusted score contributes 25% to the overall credibility score, encouraging analysts to take on challenging predictions.

