# Off-Chain Architecture

## Overview

The off-chain component handles computation-intensive tasks, data processing, and API services for optimal performance and cost efficiency.

## Services

### API Service

RESTful API and WebSocket services for client interactions.

**Responsibilities:**
- Handle HTTP requests
- Manage WebSocket connections
- Validate and process requests
- Return formatted responses

See [API/REST.md](../API/REST.md) and [API/WEBSOCKET.md](../API/WEBSOCKET.md) for API documentation.

### Scoring Engine

Deterministic scoring computation service.

**Responsibilities:**
- Compute analyst scores every 6 hours
- Generate Merkle proofs for score verification
- Maintain score history
- Provide score verification endpoints

**Scoring Interface:**

```typescript
interface ScoringInput {
  analyst_id: PublicKey;
  predictions: ResolvedPrediction[];
  time_window: TimeWindow; // 30d | 90d | all_time
  scoring_version: string; // "v1.2.0"
}

interface ScoringOutput {
  accuracy: number; // 0-100, 2 decimal precision
  calibration: number; // 0-100, Brier score derived
  volatility: number; // 0-100, rolling std dev
  risk_adjusted: number; // 0-100, difficulty-weighted
  overall_credibility: number; // 0-100, composite
  computation_hash: string; // SHA256 of inputs
  merkle_root: string; // Proof of prediction set
  computed_at: number; // Unix timestamp
}
```

**Verification:**

```typescript
function verify_score(input: ScoringInput, output: ScoringOutput): boolean {
  const recomputed = compute_score(input);
  return recomputed.computation_hash === output.computation_hash;
}
```

### Data Processing Pipeline

ETL pipeline for processing on-chain data and external sources.

**Responsibilities:**
- Index on-chain events
- Process oracle data
- Aggregate statistics
- Generate analytics

### Cache Layer

Redis-based caching for frequently accessed data.

**Cached Data:**
- Analyst profiles
- Recent predictions
- Score snapshots
- API responses

## Infrastructure

### Database

**PostgreSQL (Primary)**
- Analyst data
- Prediction records
- User accounts
- Application data

**TimescaleDB (Time-Series)**
- Historical scores
- Price data
- Metrics over time

### Message Queue

**RabbitMQ / Kafka**
- Async job processing
- Event streaming
- Score computation jobs
- Notification delivery

### File Storage

**IPFS / S3**
- Analyst avatars
- Prediction attachments
- Documentation
- Static assets

## Scalability

### Horizontal Scaling

- **API Servers:** Stateless, can scale horizontally
- **Scoring Workers:** Multiple workers process scores in parallel
- **Database Replicas:** Read replicas for high read throughput

### Caching Strategy

- **CDN:** Static assets and API responses
- **Redis:** Hot data caching
- **Application Cache:** In-memory caching for frequently accessed data

### Load Balancing

- **API Gateway:** Distributes traffic across API servers
- **Database Load Balancing:** Routes reads to replicas
- **WebSocket Load Balancing:** Sticky sessions for WebSocket connections

## Monitoring

### Metrics

- API response times
- Error rates
- Database query performance
- Cache hit rates
- Score computation times

### Logging

- Structured logging (JSON)
- Centralized log aggregation
- Error tracking and alerting

### Alerting

- Performance degradation
- Error spikes
- Service outages
- Resource exhaustion

## Deployment

### Containerization

- **Docker:** Containerized services
- **Kubernetes:** Orchestration (production)
- **Docker Compose:** Local development

### CI/CD

- **Automated Testing:** Unit and integration tests
- **Deployment Pipeline:** Automated deployments
- **Rollback Capability:** Quick rollback on issues

## API Integration

See [API/REST.md](../API/REST.md) and [API/WEBSOCKET.md](../API/WEBSOCKET.md) for detailed API documentation.
