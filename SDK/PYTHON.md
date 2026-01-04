# Python SDK

## Installation

```bash
pip install analytix-sdk
```

or

```bash
pipenv install analytix-sdk
```

## Quick Start

```python
from analytix import AnalytiXClient
from analytix.models import PredictionType, Domain
import asyncio

# Initialize
client = AnalytiXClient(
    api_key="your_api_key",
    network="mainnet-beta"
)

# Sync API
analysts = client.analysts.list(
    domain=Domain.MACRO,
    sort_by="credibility",
    limit=20
)

for analyst in analysts:
    print(f"{analyst.pseudonym}: {analyst.scores.credibility}%")

# Get predictions with filters
predictions = client.predictions.list(
    type=PredictionType.PRICE,
    status="pending",
    min_confidence=70
)

# Async streaming
async def stream_updates():
    async with client.stream() as stream:
        await stream.subscribe(["predictions:new", "predictions:resolved"])
        async for event in stream:
            if event.type == "prediction:new":
                print(f"New: {event.data['title']}")
            elif event.type == "prediction:resolved":
                print(f"Resolved: {event.data['resolution']}")

asyncio.run(stream_updates())

# Score verification
score = client.analysts.get_score("analyst_7xKX2mN2p")
is_valid = client.scoring.verify(
    analyst_id="analyst_7xKX2mN2p",
    computation_hash=score.computation_hash
)
print(f"Score verification: {'✓' if is_valid else '✗'}")
```

## Configuration

```python
from analytix import AnalytiXClient

client = AnalytiXClient(
    api_key="your_api_key",        # Required for write operations
    network="mainnet-beta",        # 'mainnet-beta' | 'devnet'
    base_url="https://api.analytix.io/v1",  # Optional
    timeout=30                      # Request timeout in seconds
)
```

## API Reference

### Analysts

#### `analysts.list(**kwargs)`

List analysts with optional filters.

```python
analysts = client.analysts.list(
    domain=Domain.MACRO,
    status="active",
    sort_by="credibility",
    order="desc",
    page=1,
    limit=20
)
```

#### `analysts.get(id, include_history=False, history_days=90)`

Get detailed analyst profile.

```python
analyst = client.analysts.get(
    "analyst_7xKX2mN2p",
    include_history=True,
    history_days=90
)
```

#### `analysts.get_predictions(id, **kwargs)`

Get all predictions by an analyst.

```python
predictions = client.analysts.get_predictions(
    "analyst_7xKX2mN2p",
    status="pending",
    limit=50
)
```

### Predictions

#### `predictions.list(**kwargs)`

List predictions with filters.

```python
predictions = client.predictions.list(
    type=PredictionType.PRICE,
    status="pending",
    domain="BTC",
    min_confidence=70
)
```

#### `predictions.get(id)`

Get prediction details.

```python
prediction = client.predictions.get("pred_abc123")
```

#### `predictions.create(data, keypair)`

Create a new prediction (analysts only).

```python
from solders.keypair import Keypair

prediction = client.predictions.create({
    "type": "price",
    "title": "BTC to reach $120K",
    "target_asset": "BTC",
    "target_price": 120000,
    "price_direction": "above",
    "confidence": 72,
    "deadline": "2025-06-30T23:59:59Z",
    "resolution_source": "pyth_btc_usd"
}, analyst_keypair)
```

### Staking

#### `staking.get_positions(wallet)`

Get all staking positions for a wallet.

```python
positions = client.staking.get_positions("7xKX...wallet")
```

#### `staking.prepare_stake(**kwargs)`

Prepare a stake transaction.

```python
result = client.staking.prepare_stake(
    analyst_id="analyst_7xKX2mN2p",
    amount_sol=25.0,
    staker_wallet="7xKX...staker"
)
transaction = result["transaction"]
```

### Streaming

#### `stream()`

Create an async WebSocket stream connection.

```python
async def stream_updates():
    async with client.stream() as stream:
        await stream.subscribe(["predictions:new", "analysts:score_update"])
        
        async for event in stream:
            if event.type == "prediction:new":
                print(f"New prediction: {event.data['title']}")
            elif event.type == "analyst:score_update":
                print(f"Score update: {event.data['new_scores']}")

asyncio.run(stream_updates())
```

## Async Support

The SDK supports both sync and async operations:

```python
# Sync
analysts = client.analysts.list()

# Async
async def fetch_analysts():
    async with client.async_client() as async_client:
        analysts = await async_client.analysts.list()
```

## Error Handling

```python
from analytix.exceptions import NotFoundError, RateLimitError

try:
    analyst = client.analysts.get("invalid_id")
except NotFoundError:
    print("Analyst not found")
except RateLimitError:
    print("Rate limit exceeded")
except Exception as e:
    print(f"Error: {e}")
```

## Type Hints

The SDK includes full type hints for better IDE support:

```python
from analytix import AnalytiXClient
from analytix.models import Analyst, Prediction

client = AnalytiXClient(api_key="key")
analyst: Analyst = client.analysts.get("id")
```

## Versioning

See [VERSIONING.md](VERSIONING.md) for SDK versioning information.
