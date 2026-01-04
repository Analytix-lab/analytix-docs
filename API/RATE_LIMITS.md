# Rate Limits & Fair Use

## Overview

Rate limits are in place to ensure fair usage and prevent abuse of the AnalytiX API.

## Rate Limit Tiers

| Tier | Requests/min | WS Connections | Burst |
|------|--------------|----------------|-------|
| Public | 30 | 1 | 10 |
| Developer | 100 | 5 | 50 |
| Pro | 500 | 20 | 200 |
| Enterprise | Custom | Unlimited | Custom |

### Public Tier

- **Requests per minute**: 30
- **WebSocket connections**: 1
- **Burst**: 10 requests
- **No API key required** for read operations

### Developer Tier

- **Requests per minute**: 100
- **WebSocket connections**: 5
- **Burst**: 50 requests
- **Requires API key**

### Pro Tier

- **Requests per minute**: 500
- **WebSocket connections**: 20
- **Burst**: 200 requests
- **Requires API key**

### Enterprise Tier

- **Custom limits** based on needs
- **Unlimited WebSocket connections**
- **Custom burst limits**
- **Dedicated support**

## Rate Limit Headers

The API includes rate limit information in response headers:

```
X-RateLimit-Limit: 100
X-RateLimit-Remaining: 99
X-RateLimit-Reset: 1702647000
```

## Rate Limit Exceeded

When rate limits are exceeded, the API returns:

- **Status Code**: `429 Too Many Requests`
- **Retry-After**: Header indicating when to retry (in seconds)

**Response:**

```json
{
  "error": {
    "code": "RATE_LIMIT_EXCEEDED",
    "message": "Rate limit exceeded. Retry after 60 seconds.",
    "retry_after": 60
  }
}
```

## Best Practices

### Implement Exponential Backoff

```javascript
async function requestWithRetry(url, options, retries = 3) {
  for (let i = 0; i < retries; i++) {
    try {
      return await fetch(url, options);
    } catch (error) {
      if (error.status === 429) {
        const retryAfter = error.headers.get('Retry-After') || Math.pow(2, i);
        await new Promise(resolve => setTimeout(resolve, retryAfter * 1000));
        continue;
      }
      throw error;
    }
  }
}
```

### Cache Responses

Cache frequently accessed data to reduce API calls:

```javascript
const cache = new Map();
const CACHE_TTL = 60000; // 1 minute

async function getAnalyst(id) {
  const cached = cache.get(id);
  if (cached && Date.now() - cached.timestamp < CACHE_TTL) {
    return cached.data;
  }
  
  const data = await client.analysts.get(id);
  cache.set(id, { data, timestamp: Date.now() });
  return data;
}
```

### Monitor Rate Limit Headers

Track your rate limit usage:

```javascript
const response = await fetch(url, options);
const remaining = response.headers.get('X-RateLimit-Remaining');
console.log(`Remaining requests: ${remaining}`);
```

### Use WebSocket for Real-Time Updates

Instead of polling, use WebSocket for real-time data:

```javascript
const stream = client.stream();
stream.subscribe('predictions:new', (event) => {
  // Handle new prediction
});
```

## WebSocket Rate Limits

WebSocket connections have separate rate limits:

- **Public**: 1 connection, public channels only
- **Developer**: 5 connections, all channels
- **Pro**: 20 connections, all channels
- **Enterprise**: Unlimited connections

Message rate limits apply per connection:
- **Public**: 10 messages per second
- **Developer**: 50 messages per second
- **Pro**: 200 messages per second
- **Enterprise**: Custom

## Increasing Limits

### Upgrade Tier

Upgrade your API key tier through the developer portal (coming Q3 2026).

### Request Custom Limits

Enterprise customers can request custom rate limits. Contact support for details.

### Best Practices for High Volume

1. **Use WebSocket** for real-time updates instead of polling
2. **Implement caching** to reduce redundant requests
3. **Batch operations** where possible
4. **Monitor usage** and optimize accordingly
5. **Contact support** before hitting limits

