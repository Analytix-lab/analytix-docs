# On-Chain Architecture

## Overview

The on-chain component of AnalytiX consists of Solana programs (smart contracts) deployed on Solana mainnet.

## Solana Programs

### analytix_registry

Core program managing analyst accounts, prediction submissions, and score state.

**Program ID (Devnet):** `AnaLyX1xR3g1sTrYPr0GrAm1d5oLaNa2B3C4D5E6F7G8`

**Key Functions:**
- Register new analysts
- Submit predictions
- Update analyst metadata
- Store score commitments

### analytix_staking

Manages stake deposits, withdrawals, reward distribution, and slashing conditions.

**Program ID (Devnet):** `AnaLyXsTaK1nGPr0GrAm2d5oLaNa3B4C5D6E7F8G9H0`

**Key Functions:**
- Deposit stakes
- Withdraw stakes
- Distribute rewards
- Execute slashing

### analytix_oracle

Multi-source oracle aggregator consuming Pyth, Chainlink, and custom resolver feeds.

**Program ID (Devnet):** `AnaLyX0rAcL3Pr0GrAm3d5oLaNa4B5C6D7E8F9G0H1I2`

**Key Functions:**
- Aggregate price feeds
- Resolve event outcomes
- Handle oracle disputes

### analytix_resolution

Handles prediction resolution, dispute mechanisms, and score updates.

**Program ID (Devnet):** `AnaLyXr3s0LvPr0GrAm4d5oLaNa5B6C7D8E9F0G1H2I3`

**Key Functions:**
- Resolve predictions
- Process disputes
- Update scores on-chain

## Account Structure

### Analyst Account

Stores analyst metadata and on-chain state:

- Wallet address
- Pseudonym
- Domain specialization
- Status (active/inactive/suspended)
- Score commitments (Merkle roots)

### Prediction Account

Stores prediction data:

- Analyst ID
- Prediction type and details
- Deadline
- Resolution status
- Oracle source

### Staking Account

Tracks staking positions:

- Analyst ID
- Staker wallet
- Staked amount
- Lock period
- Reward accrual

## Contract Interactions

Programs interact through cross-program invocations (CPIs):

1. **Registry → Staking:** When analyst is registered, staking account is initialized
2. **Registry → Resolution:** Predictions trigger resolution process
3. **Oracle → Resolution:** Oracle data feeds into resolution engine
4. **Resolution → Registry:** Resolved predictions update analyst scores

## State Management

All critical state is stored on-chain:

- Analyst registrations
- Prediction submissions
- Staking positions
- Score commitments (Merkle roots)

Non-critical data (detailed scores, historical data) is stored off-chain for efficiency.

## Gas Optimization

- **Account compression:** Minimize account data size
- **Batch operations:** Group multiple operations
- **Lazy evaluation:** Compute scores off-chain, commit on-chain
- **Account reuse:** Reuse accounts where possible

## Upgradeability

Programs use upgradeable program deployment:

- **Upgrade authority:** Controlled by governance
- **Upgrade process:** Requires governance approval
- **Backward compatibility:** Maintains data structure compatibility

## Security Considerations

- **Access controls:** Only authorized programs can modify state
- **Input validation:** All inputs are validated before processing
- **Reentrancy protection:** Programs are reentrancy-safe
- **Oracle validation:** Oracle data is validated before use

## Deployment

Programs are deployed on:
- **Devnet:** For testing and development
- **Mainnet:** Production deployment (Q3 2026)

See [GOVERNANCE/UPGRADES.md](../GOVERNANCE/UPGRADES.md) for upgrade procedures.
