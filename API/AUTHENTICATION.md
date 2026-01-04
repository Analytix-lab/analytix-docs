# Authentication

## Overview

AnalytiX API uses API keys for authentication. Read endpoints are public. Write endpoints require API key authentication.

## API Keys

### Obtaining API Keys

API keys are available through the developer portal (coming Q3 2026). For testnet access, contact the team.

### Key Types

- **Public Key**: For read-only access (optional, improves rate limits)
- **Private Key**: For write access (analysts, staking operations)
- **Admin Key**: For administrative operations (internal use)

## Authentication Methods

### Header Authentication

Include your API key in the request header:

```bash
Authorization: Bearer atx_sk_live_abc123...
```

**Example:**

```bash
curl -X POST https://api.analytix.io/v1/predictions \
  -H "Authorization: Bearer atx_sk_live_abc123..." \
  -H "Content-Type: application/json" \
  -d '{ ... }'
```

### Query Parameter (Deprecated)

Query parameter authentication is deprecated. Use header authentication instead.

## API Key Scopes

API keys have specific scopes that determine what operations they can perform:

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

### Available Scopes

- `analysts:read` - Read analyst data
- `analysts:write` - Create/update analysts (admin only)
- `predictions:read` - Read predictions
- `predictions:write` - Create predictions (analysts only)
- `staking:prepare` - Prepare staking transactions
- `staking:execute` - Execute staking transactions
- `stream:subscribe` - Subscribe to WebSocket channels
- `applications:submit` - Submit analyst applications

## Key Management

### Rotating Keys

1. Generate a new API key in the developer portal
2. Update your applications to use the new key
3. Revoke the old key after migration

### Key Permissions

Keys are scoped to specific operations. Request only the permissions you need.

### Revoking Keys

Keys can be revoked immediately through the developer portal. Revoked keys will fail authentication immediately.

## Security Best Practices

- **Never expose API keys** in client-side code
- **Use environment variables** for key storage
- **Rotate keys regularly** (every 90 days recommended)
- **Use the principle of least privilege** - request only needed scopes
- **Monitor key usage** for suspicious activity
- **Revoke unused keys** immediately

## WebSocket Authentication

WebSocket connections can optionally authenticate for private channels:

```json
{
  "type": "auth",
  "api_key": "atx_sk_live_abc123..."
}
```

Public channels (predictions:new, predictions:resolved) don't require authentication.

## Error Responses

### 401 Unauthorized

```json
{
  "error": {
    "code": "UNAUTHORIZED",
    "message": "Invalid or missing API key"
  }
}
```

### 403 Forbidden

```json
{
  "error": {
    "code": "FORBIDDEN",
    "message": "API key does not have required scope: predictions:write"
  }
}
```

### 429 Too Many Requests

```json
{
  "error": {
    "code": "RATE_LIMIT_EXCEEDED",
    "message": "Rate limit exceeded. Retry after 60 seconds.",
    "retry_after": 60
  }
}
```

