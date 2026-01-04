# JavaScript SDK

## Installation

```bash
npm install @analytix/sdk
```

or

```bash
yarn add @analytix/sdk
```

## Quick Start

```javascript
import { AnalytiX } from '@analytix/sdk';
import { Connection, Keypair } from '@solana/web3.js';

// Initialize client
const analytix = new AnalytiX({
  apiKey: 'your_api_key',
  network: 'mainnet-beta', // or 'devnet'
});

// Fetch analysts
const analysts = await analytix.analysts.list({
  domain: 'Macro',
  sortBy: 'credibility',
  limit: 20
});

// Get analyst details with score history
const analyst = await analytix.analysts.get('analyst_7xKX2mN2p', {
  includeHistory: true,
  historyDays: 90
});

// Stream real-time updates
const stream = analytix.stream();
stream.subscribe('predictions:new', (event) => {
  console.log('New prediction:', event.data);
});

stream.subscribe('analysts:score_update', (event) => {
  console.log('Score update:', event.data);
});

// Prepare stake transaction (for wallet signing)
const { transaction, estimatedFee } = await analytix.staking.prepareStake({
  analystId: 'analyst_7xKX2mN2p',
  amountSol: 25.0,
  stakerWallet: wallet.publicKey
});

// Sign and send with user's wallet
const signature = await wallet.signAndSendTransaction(transaction);

// For analysts: submit prediction
const prediction = await analytix.predictions.create({
  type: 'price',
  title: 'ETH to reach $5000',
  targetAsset: 'ETH',
  targetPrice: 5000,
  priceDirection: 'above',
  confidence: 72,
  deadline: new Date('2025-06-01'),
  resolutionSource: 'pyth_eth_usd'
}, analystKeypair);
```

## Configuration

```javascript
const client = new AnalytiX({
  apiKey: 'your_api_key',        // Required for write operations
  network: 'mainnet-beta',       // 'mainnet-beta' | 'devnet'
  baseUrl: 'https://api.analytix.io/v1', // Optional, defaults to production
  timeout: 30000                 // Request timeout in ms
});
```

## API Reference

### Analysts

#### `analysts.list(options)`

List analysts with optional filters.

```javascript
const analysts = await client.analysts.list({
  domain: 'Macro',
  status: 'active',
  sortBy: 'credibility',
  order: 'desc',
  page: 1,
  limit: 20
});
```

#### `analysts.get(id, options)`

Get detailed analyst profile.

```javascript
const analyst = await client.analysts.get('analyst_7xKX2mN2p', {
  includeHistory: true,
  historyDays: 90
});
```

#### `analysts.getPredictions(id, options)`

Get all predictions by an analyst.

```javascript
const predictions = await client.analysts.getPredictions('analyst_7xKX2mN2p', {
  status: 'pending',
  limit: 50
});
```

### Predictions

#### `predictions.list(options)`

List predictions with filters.

```javascript
const predictions = await client.predictions.list({
  type: 'price',
  status: 'pending',
  domain: 'BTC',
  minConfidence: 70
});
```

#### `predictions.get(id)`

Get prediction details.

```javascript
const prediction = await client.predictions.get('pred_abc123');
```

#### `predictions.create(data, keypair)`

Create a new prediction (analysts only).

```javascript
const prediction = await client.predictions.create({
  type: 'price',
  title: 'BTC to reach $120K',
  targetAsset: 'BTC',
  targetPrice: 120000,
  priceDirection: 'above',
  confidence: 72,
  deadline: new Date('2025-06-30'),
  resolutionSource: 'pyth_btc_usd'
}, analystKeypair);
```

### Staking

#### `staking.getPositions(wallet)`

Get all staking positions for a wallet.

```javascript
const positions = await client.staking.getPositions('7xKX...wallet');
```

#### `staking.prepareStake(options)`

Prepare a stake transaction.

```javascript
const { transaction, estimatedFee } = await client.staking.prepareStake({
  analystId: 'analyst_7xKX2mN2p',
  amountSol: 25.0,
  stakerWallet: wallet.publicKey
});
```

### Streaming

#### `stream()`

Create a WebSocket stream connection.

```javascript
const stream = client.stream();

// Subscribe to channels
stream.subscribe('predictions:new', (event) => {
  console.log('New prediction:', event.data);
});

stream.subscribe('analysts:score_update', (event) => {
  console.log('Score update:', event.data);
});

// Unsubscribe
stream.unsubscribe('predictions:new');

// Close connection
stream.close();
```

## Error Handling

```javascript
try {
  const analyst = await client.analysts.get('invalid_id');
} catch (error) {
  if (error.statusCode === 404) {
    console.log('Analyst not found');
  } else if (error.statusCode === 429) {
    console.log('Rate limit exceeded');
  } else {
    console.error('Error:', error.message);
  }
}
```

## TypeScript Support

The SDK includes full TypeScript definitions:

```typescript
import { AnalytiX, Analyst, Prediction } from '@analytix/sdk';

const client = new AnalytiX({ apiKey: 'key' });
const analyst: Analyst = await client.analysts.get('id');
```

## Versioning

See [VERSIONING.md](VERSIONING.md) for SDK versioning information.
