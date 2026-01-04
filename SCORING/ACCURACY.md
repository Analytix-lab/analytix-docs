# Accuracy Scoring

## Overview

Accuracy scoring measures how close an analyst's predictions are to actual outcomes. It is the simplest and most intuitive metric: what percentage of predictions were correct?

## Calculation

### Raw Accuracy

```
Accuracy = (Correct Predictions / Total Resolved) × 100
```

This is a straightforward percentage calculation based on binary outcomes (correct/incorrect).

### Weighted Accuracy

For more nuanced scoring, predictions can be weighted by:

- **Confidence level:** Higher confidence predictions carry more weight
- **Time horizon:** Longer-term predictions are weighted more heavily
- **Difficulty:** More difficult predictions contribute more to the score

## Time Windows

Accuracy is calculated over multiple time windows:

- **30-day rolling:** Recent performance
- **90-day rolling:** Medium-term performance
- **All-time:** Lifetime performance

The credibility score uses a weighted combination of these windows, with recent performance weighted more heavily.

## Examples

### Example 1: Simple Binary Prediction

An analyst makes 100 predictions:
- 75 resolved as correct
- 25 resolved as incorrect

```
Accuracy = (75 / 100) × 100 = 75%
```

### Example 2: Price Prediction

An analyst predicts BTC will be above $100K by a certain date:
- Prediction: BTC > $100K
- Actual outcome: BTC = $105K
- Result: **Correct**

### Example 3: Range Prediction

An analyst predicts ETH will be between $3,000-$4,000:
- Prediction: ETH in range $3,000-$4,000
- Actual outcome: ETH = $3,500
- Result: **Correct**

## Integration with Credibility Score

Accuracy contributes 35% to the overall credibility score, making it the largest single component.

