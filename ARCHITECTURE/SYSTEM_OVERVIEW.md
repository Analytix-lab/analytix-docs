# Architecture Overview

## Introduction

AnalytiX employs a hybrid on-chain/off-chain architecture optimized for cost-efficiency and real-time performance while maintaining cryptographic verifiability.

## System Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│ CLIENT LAYER                                                     │
│ ┌──────────────┐ ┌──────────────┐ ┌──────────────┐            │
│ │ Web App      │ │ Mobile SDK   │ │ Third-Party  │            │
│ └──────┬───────┘ └──────┬───────┘ └──────┬───────┘            │
└────────┼─────────────────┼─────────────────┼───────────────────┘
         │                 │                 │
         ▼                 ▼                 ▼
┌─────────────────────────────────────────────────────────────────┐
│ API GATEWAY                                                     │
│ ┌────────────────────────────────────────────────────────────┐ │
│ │ Rate Limiting │ Auth │ Load Balancing │ Request Validation│ │
│ └────────────────────────────────────────────────────────────┘ │
└─────────────────────────────┬───────────────────────────────────┘
         │                     │                     │
         ▼                     ▼                     ▼
┌───────────────┐ ┌─────────────────┐ ┌─────────────────────┐
│ REST API      │ │ WebSocket Hub  │ │ Scoring Engine      │
│ (Read/Write)  │ │ (Real-time)    │ │ (Computation)       │
└───────┬───────┘ └────────┬────────┘ └──────────┬──────────┘
        │                  │                     │
        ▼                  ▼                     ▼
┌─────────────────────────────────────────────────────────────────┐
│ DATA LAYER (OFF-CHAIN)                                          │
│ ┌──────────────┐ ┌──────────────┐ ┌──────────────┐            │
│ │ PostgreSQL   │ │ Redis        │ │ TimescaleDB  │            │
│ │ (Primary)    │ │ (Cache)       │ │ (Time-series)│            │
│ └──────────────┘ └──────────────┘ └──────────────┘            │
└─────────────────────────────────────────────────────────────────┘
        │
        ▼
┌─────────────────────────────────────────────────────────────────┐
│ BLOCKCHAIN LAYER (ON-CHAIN)                                     │
│ ┌──────────────────────────────────────────────────────────┐   │
│ │ SOLANA MAINNET                                           │   │
│ │ ┌────────────┐ ┌────────────┐ ┌────────────┐           │   │
│ │ │ Analyst    │ │ Prediction │ │ Staking    │           │   │
│ │ │ Registry   │ │ Registry   │ │ Vault      │           │   │
│ │ └────────────┘ └────────────┘ └────────────┘           │   │
│ │ ┌────────────┐ ┌────────────┐ ┌────────────┐           │   │
│ │ │ Oracle     │ │ Resolution │ │ Governance │           │   │
│ │ │ Aggregator │ │ Engine     │ │ Module     │           │   │
│ │ └────────────┘ └────────────┘ └────────────┘           │   │
│ └──────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────┘
```

## Core Components

### Client Layer

- **Web Applications:** Frontend interfaces for users
- **Mobile SDKs:** Native mobile applications
- **Third-Party Integrations:** External services and bots

### API Gateway

- **Rate Limiting:** Prevents abuse and ensures fair usage
- **Authentication:** API key validation for write operations
- **Load Balancing:** Distributes traffic across API servers
- **Request Validation:** Validates and sanitizes incoming requests

### API Services

- **REST API:** Standard HTTP endpoints for read/write operations
- **WebSocket Hub:** Real-time event streaming
- **Scoring Engine:** Computes analyst scores deterministically

### Data Layer (Off-Chain)

- **PostgreSQL:** Primary relational database
- **Redis:** Caching layer for frequently accessed data
- **TimescaleDB:** Time-series data for historical scores and metrics

### Blockchain Layer (On-Chain)

- **Analyst Registry:** Manages analyst accounts and metadata
- **Prediction Registry:** Stores prediction submissions and outcomes
- **Staking Vault:** Manages stake deposits and withdrawals
- **Oracle Aggregator:** Multi-source oracle data aggregation
- **Resolution Engine:** Handles prediction resolution and disputes
- **Governance Module:** Protocol governance and upgrades

## Data Flow

1. **User Actions:** Users interact via client applications
2. **API Processing:** Requests are validated and processed by API gateway
3. **Off-Chain Processing:** Data is stored and processed off-chain for efficiency
4. **On-Chain Commitment:** Critical state changes are committed to Solana
5. **Oracle Resolution:** Predictions are resolved via oracle network
6. **Score Updates:** Scoring engine recomputes scores every 6 hours

## Scalability

- **Horizontal Scaling:** API servers can scale independently
- **Caching:** Redis cache reduces database load
- **Read Replicas:** Database read replicas for high read throughput
- **Solana Performance:** Leverages Solana's high throughput for on-chain operations

## Security

See [SECURITY_MODEL.md](SECURITY_MODEL.md) for detailed security information.

## Related Documentation

- [On-Chain Architecture](ONCHAIN.md)
- [Off-Chain Architecture](OFFCHAIN.md)
- [Oracle System](ORACLES.md)
