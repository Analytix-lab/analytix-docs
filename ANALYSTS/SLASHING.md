# Slashing Mechanism

## Overview

Slashing is a penalty mechanism that reduces or removes staked tokens from analysts who violate rules or perform poorly.

## Slashing Conditions

### Malicious Behavior

- Intentional manipulation
- Collusion
- Fraudulent activity
- Sybil attacks

### Poor Performance

- Consistently inaccurate predictions
- Failure to meet minimum requirements
- Repeated violations

### Governance Violations

- Voting manipulation
- Governance attacks
- Protocol violations

## Slashing Amounts

Slashing amounts vary based on violation severity:

**Minor Violations (5-10% slash):**
- First-time spam violations
- Minor policy violations
- Inadvertent rule breaking

**Moderate Violations (10-25% slash):**
- Repeated violations
- Moderate manipulation attempts
- Significant policy violations

**Severe Violations (25-50% slash):**
- Intentional manipulation
- Collusion attempts
- Fraudulent activity
- Repeated moderate violations

**Critical Violations (50-100% slash):**
- Sybil attacks
- Major fraud
- Protocol attacks
- Severe malicious behavior

**Slashing Calculation:**
- Base amount from violation severity
- Can be increased for repeat offenses
- Can be decreased for cooperation/remorse
- Minimum 5% for any violation
- Maximum 100% (complete stake removal)

**Staker Impact:**
- Stakers lose proportional amount
- Example: 20% slash = stakers lose 20% of stake
- Remaining stake remains locked until unlock period

## Slashing Process

### Detection

Violations are detected through multiple mechanisms:

**Automated Detection:**
- Pattern recognition algorithms
- Anomaly detection systems
- Spam detection filters
- Sybil detection algorithms

**Community Reporting:**
- Users can report suspicious behavior
- Reports trigger investigation
- Whistleblower rewards for valid reports

**Monitoring Systems:**
- Real-time monitoring of predictions
- Score anomaly detection
- Staking pattern analysis
- Cross-account correlation

**Detection Triggers:**
- Unusual prediction patterns
- Coordinated behavior across accounts
- Score manipulation attempts
- Policy violations
- Community reports

### Investigation

When violations are detected:

**Initial Review (24 hours):**
- Automated checks verify detection
- Evidence gathered
- Preliminary assessment

**Detailed Investigation (3-7 days):**
- Human reviewers examine evidence
- Pattern analysis
- Cross-reference with other data
- Interview analyst (optional)

**Investigation Scope:**
- Review all relevant predictions
- Analyze staking patterns
- Check for coordination
- Verify evidence

**Investigation Outcome:**
- **No Violation:** Case closed, no action
- **Minor Violation:** Warning or small slash
- **Moderate Violation:** Moderate slash
- **Severe Violation:** Large slash or ban

### Execution

Slashing is executed on-chain:

**Execution Process:**
1. Investigation complete, decision made
2. Slashing proposal created (if governance required)
3. On-chain execution
4. Staked tokens slashed
5. Analyst notified
6. Stakers notified

**Execution Authority:**
- **Automated:** Minor violations, clear cases
- **Governance Vote:** Severe violations, disputed cases
- **Emergency Committee:** Critical security issues

**Execution Timeline:**
- Automated: Immediate after investigation
- Governance: 3-7 days after vote
- Emergency: Within 1 hour

**Staker Notification:**
- Immediate notification of slash
- Explanation provided
- Appeal process explained
- Remaining stake status

### Appeals

Analysts can appeal slashing decisions:

**Appeal Process:**
1. File appeal within 7 days
2. Pay appeal fee (20 SOL)
3. Submit additional evidence
4. Appeal reviewed by different committee
5. Decision: Uphold, reduce, or reverse slash

**Appeal Grounds:**
- New evidence
- Procedural errors
- Misunderstanding of facts
- Excessive penalty

**Appeal Timeline:**
- Review: 5-7 days
- Decision: Final (no further appeals)
- Execution: Immediate if reversed

**Appeal Outcomes:**
- **Upheld:** Original slash stands, fee not refunded
- **Reduced:** Slash amount reduced, partial fee refund
- **Reversed:** Slash reversed, tokens restored, fee refunded

## Prevention

Tips to avoid slashing:

**Follow Guidelines:**
- Read and understand all policies
- Follow prediction guidelines
- Maintain quality standards
- Respect platform rules

**Maintain Quality:**
- Focus on quality over quantity
- Provide well-researched predictions
- Be honest about uncertainty
- Avoid obvious/low-value predictions

**Avoid Manipulation:**
- Don't coordinate with other accounts
- Don't create multiple accounts
- Don't attempt to game scoring
- Don't manipulate oracle data

**Stay Informed:**
- Keep up with policy updates
- Participate in community discussions
- Ask questions if unsure
- Report issues you notice

**Best Practices:**
- Regular, consistent predictions
- Honest calibration
- Transparent methodology
- Professional conduct

## Examples

### Example 1: Spam Violation

**Scenario:** Analyst makes 100 low-quality predictions in one day, all obvious (e.g., "BTC will be > $0 tomorrow").

**Detection:** Automated spam detection flags unusual volume and low quality.

**Investigation:** Review confirms all predictions are obvious and low-effort.

**Slashing:** 10% slash for spam violation, warning issued.

**Outcome:** Analyst learns lesson, improves quality, no further violations.

### Example 2: Sybil Attack

**Scenario:** Analyst creates 5 fake accounts, coordinates predictions to manipulate scores.

**Detection:** Pattern recognition detects coordinated behavior, cross-account correlation.

**Investigation:** Detailed analysis confirms all accounts controlled by same entity.

**Slashing:** 75% slash on all accounts, accounts banned.

**Outcome:** Analyst loses most of stake, banned from platform.

### Example 3: Score Manipulation

**Scenario:** Analyst makes many easy predictions to inflate accuracy score, then switches to difficult predictions.

**Detection:** Anomaly detection flags sudden pattern change, risk-adjusted scoring catches manipulation.

**Investigation:** Analysis confirms intentional gaming of system.

**Slashing:** 25% slash for manipulation, credibility score reset.

**Outcome:** Analyst must rebuild credibility legitimately.

## Recovery

Recovery from slashing is possible:

**Minor Slashes (5-15%):**
- Can recover quickly
- Continue making quality predictions
- Scores will improve over time
- No permanent damage

**Moderate Slashes (15-30%):**
- Recovery takes time
- Must demonstrate improvement
- May be on probation
- Can fully recover with good performance

**Severe Slashes (30-50%):**
- Significant impact
- Long recovery period
- Must show sustained improvement
- May have restrictions

**Critical Slashes (50%+):**
- Very difficult recovery
- May be suspended
- Must appeal for reinstatement
- May never fully recover

**Recovery Strategies:**
- Focus on quality predictions
- Improve calibration
- Maintain consistency
- Build reputation slowly
- Learn from mistakes

**Support:**
- Mentorship available
- Resources provided
- Community support
- Clear path to recovery

