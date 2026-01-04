# Dispute Resolution

## Overview

The dispute resolution mechanism handles conflicts and disagreements within the AnalytiX ecosystem.

## Types of Disputes

### Prediction Disputes

- Outcome disagreements
- Oracle disputes
- Resolution disputes

### Analyst Disputes

- Performance disputes
- Slashing appeals
- Application rejections

### Governance Disputes

- Proposal disputes
- Voting disputes
- Execution disputes

## Dispute Process

### Filing a Dispute

To file a dispute, the disputant must:

1. **Submit Dispute:**
   - Use the dispute portal or API
   - Specify dispute type and target (prediction, analyst, etc.)
   - Provide initial evidence and reasoning
   - Pay dispute fee (varies by dispute type)

2. **Dispute Requirements:**
   - Clear statement of the issue
   - Evidence supporting the dispute
   - Proposed resolution
   - Bond requirement (refunded if dispute is upheld)

3. **Dispute Types:**
   - **Prediction Resolution:** Challenge outcome of resolved prediction
   - **Oracle Data:** Dispute oracle-provided data
   - **Analyst Behavior:** Report analyst misconduct
   - **Slashing Appeal:** Appeal a slashing decision

**Dispute Fees:**
- Prediction disputes: 1 SOL
- Oracle disputes: 5 SOL
- Analyst disputes: 10 SOL
- Slashing appeals: 20 SOL

Fees are refunded if dispute is upheld, otherwise used to compensate the other party.

### Review Period

After filing, disputes enter a review period:

**Initial Review (24 hours):**
- Automated checks for validity
- Rejection of clearly invalid disputes (fee refunded)
- Assignment to appropriate resolution method

**Evidence Gathering (48-72 hours):**
- Both parties can submit additional evidence
- Oracle data verified
- Expert review if needed

**Resolution Assignment:**
- Simple disputes: Automated resolution
- Medium complexity: Mediation
- High complexity: Arbitration or community vote

### Resolution Methods

#### Mediation

Mediation is used for disputes that can be resolved through discussion:

**Process:**
1. Dispute assigned to neutral mediator (selected from pool of experienced analysts)
2. Mediator reviews evidence from both parties
3. Mediation session (optional, can be async)
4. Mediator proposes resolution
5. Both parties accept or reject
6. If accepted, resolution executed
7. If rejected, escalates to arbitration

**Timeline:** 3-5 days
**Cost:** Included in dispute fee
**Binding:** Only if both parties accept

#### Arbitration

Arbitration is used for complex disputes requiring expert judgment:

**Process:**
1. Dispute assigned to arbitration panel (3 members)
2. Panel members selected from qualified pool (high credibility analysts)
3. Both parties submit evidence and arguments
4. Panel reviews and deliberates
5. Panel issues binding decision
6. Decision executed automatically

**Timeline:** 7-14 days
**Cost:** Additional 5 SOL (split between parties)
**Binding:** Yes, final decision

**Panel Selection:**
- Random selection from qualified pool
- Parties can each reject 1 panel member
- Panel members receive compensation for service

#### Community Vote

For high-stakes disputes or when arbitration is inconclusive:

**Process:**
1. Dispute escalated to governance
2. Proposal created with dispute details
3. 7-day discussion period
4. 3-day voting period
5. Stake-weighted vote determines outcome
6. Requires 60% approval, 5% quorum

**Timeline:** 10-14 days
**Cost:** Standard proposal fee (100 SOL, refunded if passes)
**Binding:** Yes, final decision

## Dispute Fees

Dispute fees serve multiple purposes:

**Fee Structure:**
- **Filing Fee:** Paid when dispute is filed (varies by type)
- **Arbitration Fee:** Additional fee if arbitration is used (5 SOL)
- **Appeal Fee:** Fee for appealing a decision (50% of original fee)

**Fee Distribution:**
- **Upheld Disputes:** Filing fee refunded, other party pays costs
- **Rejected Disputes:** Filing fee goes to other party as compensation
- **Arbitration:** Fees split between parties, panel members compensated
- **Mediation:** Fees cover mediator compensation

**Fee Rationale:**
- Prevents frivolous disputes
- Compensates parties for time
- Funds dispute resolution infrastructure

## Evidence Requirements

All disputes must include supporting evidence:

**Required Evidence:**
- **Prediction Disputes:**
  - Oracle data showing incorrect resolution
  - Alternative data sources
  - Timestamped evidence

- **Oracle Disputes:**
  - Multiple independent data sources
  - Evidence of oracle manipulation
  - Historical data comparisons

- **Analyst Disputes:**
  - Evidence of misconduct
  - Screenshots, transactions, on-chain data
  - Witness statements (optional)

**Evidence Standards:**
- Must be verifiable and timestamped
- On-chain data preferred
- Multiple sources strengthen case
- Falsified evidence results in penalties

**Evidence Submission:**
- Submit through dispute portal
- Can add evidence during review period
- Both parties can see all evidence
- Confidential evidence (rare) handled separately

## Timeline

Standard dispute resolution timelines:

**Simple Disputes (Automated):**
- Filing to resolution: 24-48 hours
- Examples: Clear oracle errors, obvious calculation mistakes

**Mediation:**
- Filing to resolution: 3-5 days
- Review: 24 hours
- Mediation: 1-2 days
- Acceptance/Rejection: 1 day

**Arbitration:**
- Filing to resolution: 7-14 days
- Review: 24 hours
- Evidence gathering: 2-3 days
- Panel deliberation: 2-5 days
- Decision execution: 1 day

**Community Vote:**
- Filing to resolution: 10-14 days
- Proposal creation: 1 day
- Discussion: 7 days
- Voting: 3 days
- Execution: 1 day

**Extensions:**
- Can be extended by mutual agreement
- Complex disputes may take longer
- Maximum 30 days for any dispute

## Appeals

Decisions can be appealed in limited circumstances:

**Appealable Decisions:**
- Arbitration panel decisions
- Slashing decisions
- Application rejections

**Appeal Process:**
1. File appeal within 7 days of decision
2. Pay appeal fee (50% of original dispute fee)
3. Appeal reviewed by higher authority
4. Original decision upheld or overturned

**Appeal Grounds:**
- Procedural errors
- New evidence discovered
- Bias or conflict of interest
- Incorrect application of rules

**Appeal Authority:**
- Arbitration appeals: Community vote
- Slashing appeals: Governance vote
- Application appeals: Review committee

**Finality:**
- Appeal decisions are final
- No further appeals allowed
- Exceptional cases may go to governance

## Examples

### Example 1: Prediction Resolution Dispute

**Scenario:** Analyst predicted BTC would be above $100K by Dec 31, 2025. Oracle resolved as $99,500 (below threshold), but analyst disputes claiming oracle error.

**Process:**
1. Analyst files dispute with 1 SOL fee
2. Evidence submitted: Multiple price sources showing BTC was $100,200 at deadline
3. Mediation: Mediator reviews oracle data and alternative sources
4. Resolution: Oracle data verified incorrect, prediction marked as correct
5. Outcome: Analyst's fee refunded, score updated, oracle issue flagged

### Example 2: Slashing Appeal

**Scenario:** Analyst was slashed 50% for alleged manipulation. Analyst appeals claiming false detection.

**Process:**
1. Analyst files appeal with 10 SOL fee
2. Evidence submitted: Explanation of prediction patterns, data showing legitimate analysis
3. Arbitration: Panel reviews slashing decision and new evidence
4. Resolution: Panel determines slashing was incorrect
5. Outcome: Slashing reversed, staked tokens restored, appeal fee refunded

### Example 3: Oracle Dispute

**Scenario:** Prediction resolved using Pyth feed, but staker disputes claiming Chainlink showed different price.

**Process:**
1. Staker files dispute with 5 SOL fee
2. Evidence: Both Pyth and Chainlink data, analysis showing discrepancy
3. Community Vote: High-stakes dispute goes to governance
4. Resolution: Community votes to use median of both sources
5. Outcome: Prediction re-resolved, both parties compensated

