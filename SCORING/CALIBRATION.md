# Confidence Calibration

## Overview

Calibration measures how well an analyst's probability estimates match actual outcome frequencies. A well-calibrated analyst with 70% confidence should be correct approximately 70% of the time.

## What is Calibration?

Calibration is about honesty in probability assessment. An analyst who consistently assigns 90% confidence but is only correct 60% of the time is overconfident and poorly calibrated.

## Calculation

### Expected Calibration Error (ECE)

```
Calibration = 100 - Σ|Expected% - Actual%| / buckets
```

Predictions are grouped into confidence buckets (e.g., 50-60%, 60-70%, 70-80%, etc.), and the difference between expected and actual accuracy is measured for each bucket.

### Brier Score

The Brier Score is also used as a secondary calibration metric:

```
Brier Score = (1/n) × Σ(confidence - outcome)²
```

Lower Brier scores indicate better calibration.

## Calibration Bins

Predictions are grouped into confidence ranges:

- 50-60%
- 60-70%
- 70-80%
- 80-90%
- 90-100%

For each bin, we calculate:
- **Expected accuracy:** The midpoint of the range (e.g., 65% for 60-70%)
- **Actual accuracy:** The percentage of correct predictions in that bin

## Penalties

Overconfident predictions are penalized heavily. If an analyst consistently assigns high confidence but performs poorly, their calibration score will drop significantly.

## Examples

### Well-Calibrated Analyst

An analyst makes predictions across different confidence levels:

| Confidence Range | Expected | Actual | Difference |
|-----------------|----------|--------|------------|
| 50-60% | 55% | 57% | 2% |
| 60-70% | 65% | 63% | 2% |
| 70-80% | 75% | 76% | 1% |
| 80-90% | 85% | 84% | 1% |

Average difference: 1.5% → **Excellent calibration**

### Overconfident Analyst

| Confidence Range | Expected | Actual | Difference |
|-----------------|----------|--------|------------|
| 70-80% | 75% | 55% | 20% |
| 80-90% | 85% | 60% | 25% |
| 90-100% | 95% | 65% | 30% |

Average difference: 25% → **Poor calibration, heavy penalty**

## Integration with Credibility Score

Calibration contributes 30% to the overall credibility score, making it the second-largest component after accuracy.

