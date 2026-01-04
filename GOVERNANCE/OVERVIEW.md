# Governance Overview

## Introduction

AnalytiX uses a decentralized governance model where token holders and analysts participate in decision-making.

## Governance Structure

### Proposals

Proposals are the mechanism for suggesting changes to the protocol:

**Proposal Types:**
1. **Protocol Upgrades:** Smart contract changes, parameter updates
2. **Treasury Allocation:** Spending from protocol treasury
3. **Governance Changes:** Modifications to governance process itself
4. **Policy Updates:** Changes to analyst policies, slashing rules, etc.
5. **Partnerships:** Strategic partnerships and integrations

**Proposal Process:**
1. **Submission:** Proposer submits with required deposit (100 SOL, refunded if passed or rejected after discussion)
2. **Discussion:** 7-14 day discussion period on governance forum
3. **Amendment:** Proposer can amend based on feedback
4. **Voting:** On-chain vote with specified duration and thresholds
5. **Execution:** Automatic execution if vote passes, or manual execution for complex proposals

**Proposal Requirements:**
- Clear title and description
- Technical specification (for technical proposals)
- Impact analysis
- Implementation plan
- Budget (if requires treasury funds)

### Voting

Voting is conducted on-chain for transparency:

**Voting Mechanism:**
- **Weighted Voting:** Votes weighted by stake/tokens held
- **Quorum:** Minimum participation required (varies by proposal type)
- **Threshold:** Approval percentage required (varies by proposal type)
- **Duration:** 3 days for standard proposals, 1 day for urgent matters

**Voting Options:**
- **Yes:** Approve the proposal
- **No:** Reject the proposal
- **Abstain:** No opinion (counts toward quorum but not approval)

**Voting Thresholds:**
- Protocol upgrades: 67% approval, 10% quorum
- Parameter changes: 51% approval, 5% quorum
- Treasury allocation: 60% approval, 7% quorum
- Policy updates: 55% approval, 5% quorum

**Voting Power:**
- Token holders: 1 vote per token
- Analysts: Additional voting power based on credibility score (up to 2x multiplier)
- Stakers: Voting power proportional to staked amount

### Execution

Proposal execution depends on type:

**Automatic Execution:**
- Parameter changes can execute automatically after vote
- Simple treasury transfers execute automatically
- Some protocol upgrades execute automatically

**Manual Execution:**
- Complex smart contract upgrades require manual deployment
- Multi-step processes require sequential execution
- Emergency committee can execute urgent proposals

**Execution Timeline:**
- Immediate: Parameter changes, simple treasury transfers
- 24 hours: Most protocol upgrades
- 7 days: Complex multi-step upgrades
- Custom: As specified in proposal

**Failed Execution:**
If execution fails, proposal can be re-executed or governance can vote to cancel.

## Participants

### Token Holders

Token holders are the primary governance participants:

**Rights:**
- Submit proposals (with deposit)
- Vote on all proposals
- Delegate voting power to representatives
- Participate in treasury governance
- Access governance forums and discussions

**Responsibilities:**
- Stay informed about proposals
- Vote responsibly based on protocol health
- Participate in discussions
- Report issues or concerns

**Voting Power:**
- Proportional to token holdings
- Can delegate to trusted representatives
- Can join voting pools for collective action

### Analysts

Analysts have enhanced governance participation:

**Rights:**
- Submit proposals (reduced deposit: 50 SOL)
- Vote with credibility-weighted power (up to 2x multiplier)
- Propose analyst policy changes
- Participate in dispute resolution

**Responsibilities:**
- Provide expert input on technical proposals
- Represent analyst community interests
- Maintain active participation
- Help evaluate other analyst applications (optional)

**Voting Power:**
- Base voting power from token holdings
- Credibility multiplier: 1.0x to 2.0x based on credibility score
- Example: Analyst with 1000 tokens and 80% credibility = 1600 voting power

### Core Team

The core team provides technical expertise and operational support:

**Role:**
- Technical implementation of approved proposals
- Maintain protocol infrastructure
- Provide technical analysis for proposals
- Emergency response and security

**Limitations:**
- No special voting power
- Cannot unilaterally change protocol
- Must follow governance decisions
- Transparent about all actions

**Responsibilities:**
- Implement governance decisions
- Maintain and upgrade infrastructure
- Security monitoring and response
- Community communication

## Governance Areas

### Protocol Parameters

Protocol parameters control various aspects of the system:

**Governable Parameters:**
- Scoring weights (accuracy, calibration, etc.)
- Slashing thresholds and amounts
- Minimum staking amounts
- Oracle aggregation weights
- Dispute resolution parameters
- Fee structures

**Parameter Change Process:**
1. Proposal submitted with justification
2. 7-day discussion period
3. Vote: 51% approval, 5% quorum
4. Immediate execution if passed

**Parameter Categories:**
- **Critical:** Require 67% approval (scoring weights, slashing)
- **Standard:** Require 51% approval (fees, minimums)
- **Minor:** Require 40% approval (UI parameters, display settings)

### Upgrades

See [UPGRADES.md](UPGRADES.md) for upgrade governance.

### Disputes

See [DISPUTES.md](DISPUTES.md) for dispute resolution.

### Treasury

The protocol treasury is funded by:
- Protocol fees (percentage of staking rewards)
- Penalties and slashing
- Initial funding

**Treasury Governance:**
- All spending requires governance approval
- Proposals must specify amount and purpose
- Requires 60% approval, 7% quorum
- Spending categories:
  - Security audits
  - Development and infrastructure
  - Marketing and growth
  - Grants and partnerships
  - Emergency reserves

**Treasury Transparency:**
- All transactions are on-chain and public
- Monthly treasury reports published
- Annual budget proposals

## Voting Power

Voting power is calculated as:

```
Base Voting Power = Token Holdings

For Analysts:
Analyst Voting Power = Base Voting Power × Credibility Multiplier

Credibility Multiplier = 1.0 + (Credibility Score / 100)
(Maximum 2.0x multiplier at 100% credibility)
```

**Examples:**
- Token holder with 10,000 tokens = 10,000 voting power
- Analyst with 10,000 tokens and 75% credibility = 17,500 voting power
- Analyst with 10,000 tokens and 100% credibility = 20,000 voting power

**Delegation:**
- Token holders can delegate voting power to representatives
- Delegation can be revoked at any time
- Delegates vote on behalf of delegators

## Proposal Lifecycle

1. **Draft:** Proposal created but not yet submitted
2. **Submitted:** Proposal submitted with deposit, enters discussion
3. **Discussion:** 7-14 day discussion period
   - Community provides feedback
   - Proposer can amend proposal
   - Technical review conducted
4. **Voting:** 3-day voting period
   - On-chain voting
   - Real-time results visible
5. **Passed:** Proposal approved, enters execution queue
6. **Executed:** Proposal implemented
7. **Completed:** Proposal fully implemented and verified

**Alternative Paths:**
- **Rejected:** Vote fails, deposit refunded
- **Cancelled:** Proposer withdraws during discussion
- **Expired:** Proposal not executed within timeframe

## Participation Incentives

To encourage governance participation:

**Direct Incentives:**
- Voting rewards: Small token rewards for active voters
- Proposal rewards: Successful proposers receive bonus
- Analyst bonuses: Active analyst participation rewarded

**Indirect Benefits:**
- Shape protocol direction
- Protect investments
- Build reputation
- Access to early information

**Participation Tiers:**
- **Active Voter:** Votes on >80% of proposals, receives voting rewards
- **Proposer:** Successfully proposes and passes proposals
- **Governance Contributor:** Provides valuable input in discussions

