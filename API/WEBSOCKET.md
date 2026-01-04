# WebSocket Real-time Feeds

## Connection

```
wss://stream.analytix.io/v1
```

Real-time event streams for predictions, scores, and staking activity. Supports subscription-based filtering.

## Connection & Authentication

### Connect

```javascript
const ws = new WebSocket('wss://stream.analytix.io/v1');
```

### Authenticate (optional, for private channels)

```json
{
  "type": "auth",
  "api_key": "your_api_key"
}
```

### Subscribe to channels

```json
{
  "type": "subscribe",
  "channels": [
    "predictions:new",
    "predictions:resolved",
    "analysts:score_update",
    "staking:analyst_7xKX2mN2p"
  ]
}
```

## Event Types

### predictions:new

Emitted when analyst publishes new prediction.

**Event:**

```json
{
  "type": "prediction:new",
  "data": {
    "id": "pred_xyz789",
    "analyst_id": "analyst_7xKX2mN2p",
    "analyst_pseudonym": "CryptoSage",
    "type": "price",
    "title": "SOL to reach $300",
    "confidence": 75,
    "deadline": "2025-03-01T00:00:00Z",
    "created_at": "2025-12-15T14:30:00Z"
  },
  "timestamp": 1702647000000
}
```

### predictions:resolved

Emitted when prediction outcome is determined.

**Event:**

```json
{
  "type": "prediction:resolved",
  "data": {
    "id": "pred_abc123",
    "resolution": "correct",
    "actual_outcome": "BTC reached $98,500",
    "oracle_source": "pyth_btc_usd",
    "resolved_at": "2025-12-15T00:00:00Z",
    "score_impact": {
      "accuracy_delta": 0.3,
      "credibility_delta": 0.2
    }
  },
  "timestamp": 1702598400000
}
```

### analysts:score_update

Emitted on scheduled score recomputation (every 6h).

**Event:**

```json
{
  "type": "analyst:score_update",
  "data": {
    "analyst_id": "analyst_7xKX2mN2p",
    "previous_scores": {
      "credibility": 72.1
    },
    "new_scores": {
      "credibility": 72.4
    },
    "computation_hash": "sha256:abc123...",
    "merkle_proof": ["0x...", "0x..."]
  },
  "timestamp": 1702641600000
}
```

### staking:{analyst_id}

Per-analyst staking activity stream.

**Event:**

```json
{
  "type": "stake:new",
  "data": {
    "analyst_id": "analyst_7xKX2mN2p",
    "staker": "7xKX...staker",
    "amount_sol": 25.0,
    "tx_signature": "5abc...",
    "new_total_staked_sol": 12475.5
  },
  "timestamp": 1702647300000
}
```

## Unsubscribing

```json
{
  "type": "unsubscribe",
  "channels": ["predictions:new"]
}
```

## Heartbeat

The server sends periodic ping messages. Clients should respond with pong to maintain connection.

## Error Handling

Errors are sent as JSON messages:

```json
{
  "type": "error",
  "code": "INVALID_CHANNEL",
  "message": "Channel not found"
}
```

## Rate Limits

See [RATE_LIMITS.md](RATE_LIMITS.md) for WebSocket-specific rate limits.

## Examples

### JavaScript Example

```javascript
const ws = new WebSocket('wss://stream.analytix.io/v1');

ws.onopen = () => {
  ws.send(JSON.stringify({
    type: 'subscribe',
    channels: ['predictions:new', 'analysts:score_update']
  }));
};

ws.onmessage = (event) => {
  const data = JSON.parse(event.data);
  console.log('Received:', data);
};
```
