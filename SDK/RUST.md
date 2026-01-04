# Rust SDK

## Installation

Add to your `Cargo.toml`:

```toml
[dependencies]
analytix-rs = "0.1"
solana-sdk = "1.18"
tokio = { version = "1", features = ["full"] }
```

## Quick Start

```rust
use analytix::{AnalytiXClient, Domain, Network};
use solana_sdk::signature::Keypair;

#[tokio::main]
async fn main() -> Result<(), Box<dyn std::error::Error>> {
    // Initialize client
    let client = AnalytiXClient::new(
        "your_api_key",
        Network::MainnetBeta
    )?;

    // Fetch top analysts
    let analysts = client
        .analysts()
        .list()
        .domain(Domain::Macro)
        .sort_by("credibility")
        .limit(20)
        .send()
        .await?;

    for analyst in analysts.data {
        println!(
            "{}: {:.1}%",
            analyst.pseudonym,
            analyst.scores.credibility
        );
    }

    // Direct on-chain interaction
    let registry = client.programs().registry();
    let analyst_account = registry
        .get_analyst("analyst_7xKX2mN2p")
        .await?;

    // Verify score on-chain
    let is_valid = registry
        .verify_score_commitment(
            &analyst_account,
            &analyst.scores.computation_hash
        )
        .await?;

    println!("On-chain verification: {}", is_valid);

    Ok(())
}
```

## Configuration

```rust
use analytix::{AnalytiXClient, Network};

let client = AnalytiXClient::new(
    "your_api_key",           // Required for write operations
    Network::MainnetBeta       // Network::MainnetBeta | Network::Devnet
)?;
```

## API Reference

### Analysts

#### `analysts().list()`

List analysts with optional filters.

```rust
let analysts = client
    .analysts()
    .list()
    .domain(Domain::Macro)
    .status(Status::Active)
    .sort_by("credibility")
    .order(Order::Desc)
    .page(1)
    .limit(20)
    .send()
    .await?;
```

#### `analysts().get(id)`

Get detailed analyst profile.

```rust
let analyst = client
    .analysts()
    .get("analyst_7xKX2mN2p")
    .include_history(true)
    .history_days(90)
    .send()
    .await?;
```

### Predictions

#### `predictions().list()`

List predictions with filters.

```rust
let predictions = client
    .predictions()
    .list()
    .prediction_type(PredictionType::Price)
    .status(Status::Pending)
    .domain("BTC")
    .min_confidence(70)
    .send()
    .await?;
```

#### `predictions().get(id)`

Get prediction details.

```rust
let prediction = client
    .predictions()
    .get("pred_abc123")
    .send()
    .await?;
```

### Staking

#### `staking().get_positions(wallet)`

Get all staking positions for a wallet.

```rust
let positions = client
    .staking()
    .get_positions("7xKX...wallet")
    .send()
    .await?;
```

#### `staking().prepare_stake(options)`

Prepare a stake transaction.

```rust
let result = client
    .staking()
    .prepare_stake(PrepareStakeOptions {
        analyst_id: "analyst_7xKX2mN2p".to_string(),
        amount_sol: 25.0,
        staker_wallet: wallet.pubkey(),
    })
    .send()
    .await?;
```

### On-Chain Programs

#### Direct Program Interaction

```rust
let registry = client.programs().registry();

// Get analyst account
let analyst_account = registry
    .get_analyst("analyst_7xKX2mN2p")
    .await?;

// Verify score commitment
let is_valid = registry
    .verify_score_commitment(
        &analyst_account,
        &computation_hash
    )
    .await?;
```

## Error Handling

```rust
use analytix::Error;

match client.analysts().get("invalid_id").send().await {
    Ok(analyst) => println!("Found: {}", analyst.pseudonym),
    Err(Error::NotFound) => println!("Analyst not found"),
    Err(Error::RateLimitExceeded) => println!("Rate limit exceeded"),
    Err(e) => eprintln!("Error: {}", e),
}
```

## Async/Await

The SDK is fully async and uses Tokio:

```rust
#[tokio::main]
async fn main() -> Result<(), Box<dyn std::error::Error>> {
    let client = AnalytiXClient::new("key", Network::MainnetBeta)?;
    let analysts = client.analysts().list().send().await?;
    Ok(())
}
```

## Type Safety

The SDK provides strong type safety:

```rust
use analytix::models::{Analyst, Prediction, Domain};

let analyst: Analyst = client.analysts().get("id").send().await?;
let domain: Domain = analyst.domain;
```

## Versioning

See [VERSIONING.md](VERSIONING.md) for SDK versioning information.

