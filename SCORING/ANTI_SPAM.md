# Anti-Spam Penalty

## Overview

Analysts who post excessive low-quality predictions face score dampening. Quality over quantity is enforced algorithmically.

## Purpose

Prevents analysts from gaming the system by:
- Making many low-effort predictions
- Spamming obvious predictions
- Manipulating volume to inflate scores
- Creating noise that drowns out quality analysis

## Detection Methods

### Volume Analysis

The system monitors prediction frequency and flags unusual patterns:

- **Excessive posting:** More than X predictions per day/week
- **Rapid-fire predictions:** Multiple predictions in short time windows
- **Low-quality patterns:** Predictions with minimal research or reasoning

### Quality Metrics

Each prediction is evaluated for:

- **Description length:** Minimum required detail
- **Reasoning quality:** Evidence and methodology provided
- **Uniqueness:** Avoids duplicate or near-duplicate predictions
- **Engagement:** Community response and staking activity

### Pattern Recognition

The system detects suspicious patterns:

- **Copy-paste predictions:** Similar wording across many predictions
- **Obvious predictions:** Predictions with >95% historical accuracy
- **Sybil behavior:** Multiple accounts with similar patterns

## Penalties

### Score Dampening

Analysts with high spam scores face credibility score reduction:

```
Adjusted Credibility = Base Credibility × (1 - spam_penalty)
```

Spam penalty ranges from 0% (no penalty) to 50% (maximum penalty).

### Temporary Restrictions

- **Rate limiting:** Reduced prediction submission rate
- **Visibility reduction:** Lower ranking in analyst lists
- **Staking restrictions:** Reduced ability to attract stakes

### Escalation

Repeated violations can lead to:

- **Temporary suspension:** 7-30 day suspension
- **Review process:** Manual review of all predictions
- **Permanent ban:** For severe or repeated violations

## Quality Thresholds

To avoid penalties, analysts should maintain:

- **Minimum quality score:** Average prediction quality above threshold
- **Research depth:** Sufficient reasoning and evidence
- **Engagement:** Predictions that attract legitimate staking interest
- **Diversity:** Predictions across different domains and time horizons

## Examples

### Example 1: Spam Pattern

An analyst makes 50 predictions in one day:
- All are obvious (e.g., "BTC will be > $0 tomorrow")
- Minimal descriptions
- No unique reasoning
- **Result:** High spam score, credibility penalty applied

### Example 2: Quality Pattern

An analyst makes 5 predictions per week:
- Each with detailed research
- Unique reasoning and evidence
- Varied domains and time horizons
- **Result:** Low spam score, no penalty

## Reporting

Users can report suspicious behavior. Reported analysts are flagged for review by the governance system.

See [GOVERNANCE/DISPUTES.md](../GOVERNANCE/DISPUTES.md) for dispute resolution.

