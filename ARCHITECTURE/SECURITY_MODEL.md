# Security & Trust Model

## Overview

The AnalytiX protocol security model relies on multiple layers of security and trust assumptions. Understand these before integrating.

## Security Assumptions

⚠️ **Warning:** The AnalytiX protocol security model relies on the following assumptions. Understand these before integrating.

## Trust Hierarchy

### 1. Solana Validators

**Trust Level:** High (Standard blockchain security)

Transaction ordering and finality. Standard Solana security assumptions apply.

- **Assumption:** >33% of stake is honest
- **Risk:** If >67% of validators collude, they can reorder or censor transactions
- **Mitigation:** Standard Solana security model

### 2. Oracle Network

**Trust Level:** High (Established oracle networks)

Price feeds from Pyth/Chainlink. Resolution depends on oracle liveness and accuracy.

- **Assumption:** Oracle networks provide accurate data
- **Risk:** Oracle manipulation or downtime
- **Mitigation:** Multi-source aggregation, TWAP, dispute mechanism

### 3. Resolver Network

**Trust Level:** Medium (Decentralized but stake-weighted)

Event outcomes resolved by stake-weighted voting. Subject to collusion if >67% stake coordinates.

- **Assumption:** No single entity controls >67% of resolver stake
- **Risk:** Coordinated attack by large stakers
- **Mitigation:** Distributed resolver network, dispute mechanism, slashing

### 4. Off-chain Indexer

**Trust Level:** Medium (Centralized infrastructure)

API and WebSocket depend on centralized infrastructure. Data is verifiable against on-chain state.

- **Assumption:** Indexer provides accurate data
- **Risk:** Indexer downtime or incorrect data
- **Mitigation:** Data is verifiable on-chain, multiple indexers possible

## Attack Vectors & Mitigations

### Sybil Analysts

**Attack:** Creating multiple fake analysts to manipulate markets.

**Mitigation:**
- Application review process
- Minimum stake requirement
- Slashing for coordinated behavior
- Anti-spam penalties

### Oracle Manipulation

**Attack:** Corrupting price feeds to force incorrect resolutions.

**Mitigation:**
- Multi-source aggregation (Pyth, Chainlink, CoinGecko)
- TWAP over resolution window
- Dispute mechanism with 48-hour challenge period
- Bond requirements for challenges

### Score Farming

**Attack:** Gaming the scoring system with low-risk predictions.

**Mitigation:**
- Difficulty weighting (risk-adjusted scoring)
- Anti-spam penalties
- Calibration requirements
- Minimum quality thresholds

### Resolver Collusion

**Attack:** Large stakers coordinate to resolve predictions incorrectly.

**Mitigation:**
- Distributed resolver network
- Stake-weighted voting (requires >67% coordination)
- Dispute mechanism
- Slashing for malicious resolvers

## API Authentication

Read endpoints are public. Write endpoints require API key authentication.

### Header Authentication

```bash
curl -X POST https://api.analytix.io/v1/predictions \
  -H "Authorization: Bearer atx_sk_live_abc123..." \
  -H "Content-Type: application/json" \
  -d '{ ... }'
```

### API Key Scopes

```json
{
  "key_id": "atx_sk_live_abc123",
  "scopes": [
    "analysts:read",
    "predictions:read",
    "predictions:write",
    "staking:prepare",
    "stream:subscribe"
  ],
  "rate_limits": {
    "requests_per_minute": 100,
    "websocket_connections": 5
  }
}
```

See [API/AUTHENTICATION.md](../API/AUTHENTICATION.md) for detailed authentication documentation.

## Rate Limits & Fair Use

| Tier | Requests/min | WS Connections | Burst |
|------|--------------|----------------|-------|
| Public | 30 | 1 | 10 |
| Developer | 100 | 5 | 50 |
| Pro | 500 | 20 | 200 |
| Enterprise | Custom | Unlimited | Custom |

See [API/RATE_LIMITS.md](../API/RATE_LIMITS.md) for detailed rate limiting information.

## Best Practices

### For Developers

1. **Verify On-Chain State:** Don't trust API responses alone; verify critical data on-chain
2. **Handle Rate Limits:** Implement exponential backoff for rate limit errors
3. **Validate Inputs:** Always validate user inputs before submitting transactions
4. **Secure API Keys:** Never expose API keys in client-side code
5. **Monitor Scores:** Verify score computations independently when possible

### For Analysts

1. **Secure Keys:** Protect your analyst keypair
2. **Verify Resolutions:** Check oracle data before predictions resolve
3. **Monitor Score:** Track your score changes and understand the impact
4. **Report Issues:** Report suspicious activity or disputes promptly

### For Stakers

1. **Research Analysts:** Review analyst history before staking
2. **Diversify:** Don't stake all capital on a single analyst
3. **Monitor Positions:** Track your staking positions regularly
4. **Understand Risks:** Be aware of slashing risks for analysts

## Incident Response

### Reporting Security Issues

Report security vulnerabilities to: security@analytix.io

**Include:**
- Description of the vulnerability
- Steps to reproduce
- Potential impact
- Suggested fix (if any)

### Response Process

1. **Acknowledgment:** Within 24 hours
2. **Investigation:** Within 7 days
3. **Fix Development:** Priority based on severity
4. **Disclosure:** Coordinated disclosure after fix

## Security Audits

- **Q2 2026:** Multiple independent security audits
- **Ongoing:** Bug bounty program
- **Regular:** Code reviews and security assessments

## Known Vulnerabilities

Currently, no known critical vulnerabilities. This section will be updated if vulnerabilities are discovered.
