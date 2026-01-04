# REST API Reference

## Base URL

```
https://api.analytix.io/v1
```

All endpoints return JSON. Authentication via API key in header for write operations.

## Authentication

See [AUTHENTICATION.md](AUTHENTICATION.md) for authentication details.

## Rate Limits

See [RATE_LIMITS.md](RATE_LIMITS.md) for rate limiting information.

## Analyst Endpoints

### GET /analysts

Retrieve paginated list of analysts with optional filters.

**Query Parameters:**

```json
{
  "domain": "BTC" | "ETH" | "Macro" | "DeFi" | "Events" | "Altcoins",
  "status": "active" | "inactive" | "pending",
  "sort_by": "credibility" | "accuracy" | "staked" | "recent",
  "order": "asc" | "desc",
  "page": number,
  "limit": number // max 100
}
```

**Response:**

```json
{
  "data": [
    {
      "id": "analyst_7xKX2mN2p",
      "pseudonym": "CryptoSage",
      "wallet": "7xKX...mN2p",
      "domain": "Macro",
      "status": "active",
      "scores": {
        "accuracy": 72.4,
        "calibration": 68.9,
        "volatility": 12.3,
        "risk_adjusted": 71.2,
        "credibility": 74.1
      },
      "stats": {
        "total_predictions": 156,
        "resolved": 142,
        "correct": 103,
        "total_staked_sol": 12450.5,
        "unique_stakers": 89
      },
      "trend": {
        "direction": "up",
        "value": 2.3
      },
      "joined_at": "2025-03-15T00:00:00Z"
    }
  ],
  "pagination": {
    "page": 1,
    "limit": 20,
    "total": 156,
    "has_more": true
  }
}
```

### GET /analysts/:id

Retrieve detailed analyst profile with historical scores.

**Response includes:**

```json
{
  "analyst": {
    // ... analyst object
  },
  "score_history": [
    {
      "date": "2025-12-01",
      "credibility": 72.1,
      "accuracy": 71.5
    },
    {
      "date": "2025-11-01",
      "credibility": 70.8,
      "accuracy": 69.2
    }
  ],
  "calibration_curve": [
    {
      "bucket": "50-60%",
      "expected": 55,
      "actual": 58.2
    },
    {
      "bucket": "60-70%",
      "expected": 65,
      "actual": 62.1
    }
  ],
  "recent_predictions": [
    // ... prediction objects
  ]
}
```

### GET /analysts/:id/predictions

Retrieve all predictions by a specific analyst.

## Prediction Endpoints

### GET /predictions

Query predictions with filters.

**Query Parameters:**

```json
{
  "type": "price" | "binary" | "range",
  "status": "pending" | "resolved" | "expired",
  "domain": string,
  "asset": string,
  "analyst_id": string,
  "min_confidence": number,
  "deadline_before": ISO8601,
  "deadline_after": ISO8601
}
```

### POST /predictions

Submit a new prediction (analysts only). Requires authentication.

**Request Body:**

```json
{
  "type": "price",
  "title": "BTC to reach $120K by Q2 2025",
  "description": "Based on halving cycle analysis...",
  "target_asset": "BTC",
  "target_price": 120000,
  "price_direction": "above",
  "confidence": 72,
  "time_horizon": "6 months",
  "deadline": "2025-06-30T23:59:59Z",
  "resolution_source": "pyth_btc_usd",
  "signature": "base64_encoded_wallet_signature"
}
```

## Staking Endpoints

### GET /staking/positions/:wallet

Get all staking positions for a wallet.

**Response:**

```json
{
  "positions": [
    {
      "analyst_id": "analyst_7xKX2mN2p",
      "analyst_pseudonym": "CryptoSage",
      "staked_amount_sol": 50.5,
      "staked_at": "2025-11-15T00:00:00Z",
      "unrealized_pnl": 2.34,
      "locked_until": null
    }
  ],
  "total_staked_sol": 150.75,
  "total_unrealized_pnl": 8.92
}
```

### POST /staking/stake

Prepare a stake transaction (returns unsigned transaction). Requires authentication.

**Request:**

```json
{
  "analyst_id": "analyst_7xKX2mN2p",
  "amount_sol": 25.0,
  "staker_wallet": "7xKX...staker"
}
```

**Response:**

```json
{
  "transaction": "base64_encoded_unsigned_tx",
  "expires_at": "2025-12-15T12:05:00Z",
  "estimated_fee_sol": 0.000005
}
```

## Analyst Application API

### POST /applications

Submit analyst application.

**Request Body:**

```json
{
  "pseudonym": "QuantMaster",
  "wallet": "7xKX...app1",
  "domains": ["DeFi", "Macro"],
  "methodology": "Quantitative on-chain analysis with ML models",
  "experience_years": 5,
  "social_links": {
    "twitter": "@quantmaster",
    "substack": "quantmaster.substack.com"
  },
  "sample_prediction": {
    "type": "price",
    "title": "ETH to reach $5K by March 2025",
    "confidence": 68,
    "reasoning": "Based on staking yield compression..."
  },
  "posting_frequency": "weekly",
  "self_stake_commitment": true,
  "signature": "base64_wallet_sig"
}
```

**Response:**

```json
{
  "application_id": "app_abc123",
  "status": "pending",
  "submitted_at": "2025-12-15T12:00:00Z",
  "estimated_review_days": 7
}
```

### GET /applications/:id

Check application status.

## Response Format

All responses follow a consistent JSON format. Error responses include an `error` field with details.

## Error Handling

Errors are returned with appropriate HTTP status codes:

- `400` - Bad Request
- `401` - Unauthorized
- `404` - Not Found
- `429` - Rate Limit Exceeded
- `500` - Internal Server Error

## Pagination

Paginated endpoints support `page` and `limit` parameters. Responses include pagination metadata.
