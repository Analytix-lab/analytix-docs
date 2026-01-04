# Data Models

## Analyst

```typescript
interface Analyst {
  // Identity
  id: string; // "analyst_7xKX2mN2p"
  pseudonym: string; // "CryptoSage"
  wallet: PublicKey; // Solana wallet address
  avatar_url: string; // IPFS or generated
  
  // Classification
  domain: Domain; // "Macro" | "BTC" | "DeFi" | ...
  status: AnalystStatus; // "active" | "inactive" | "suspended"
  methodology: string; // Free-text description
  
  // Scores (computed, not stored directly)
  scores: {
    accuracy: number; // 0-100, 2 decimal
    calibration: number; // 0-100, Brier-derived
    volatility: number; // 0-100, lower is better
    risk_adjusted: number; // 0-100, difficulty-weighted
    credibility: number; // 0-100, composite
  };
  
  // Statistics
  stats: {
    total_predictions: number;
    resolved_predictions: number;
    correct_predictions: number;
    avg_confidence: number;
    posting_frequency: PostingFreq; // "daily" | "weekly" | ...
  };
  
  // Staking
  staking: {
    total_staked_sol: number;
    unique_stakers: number;
    self_staked_sol: number;
  };
  
  // Metadata
  joined_at: ISO8601;
  last_prediction_at: ISO8601;
  social_links: SocialLinks;
}
```

## Prediction

```typescript
interface Prediction {
  id: string; // "pred_abc123"
  analyst_id: string;
  
  // Type-specific structure
  type: "price" | "binary" | "range";
  
  // Common fields
  title: string;
  description: string;
  domain: Domain;
  confidence: number; // 50-100
  time_horizon: string; // "1 week" | "3 months" | ...
  deadline: ISO8601;
  
  // Price prediction fields
  target_asset?: string; // "BTC", "ETH", etc.
  target_price?: number;
  price_direction?: "above" | "below";
  
  // Range prediction fields
  range_low?: number;
  range_high?: number;
  
  // Binary prediction fields
  binary_outcome?: string; // Description of "yes" outcome
  
  // Resolution
  resolution: {
    status: "pending" | "correct" | "incorrect" | "expired" | "disputed";
    source?: string; // "pyth_btc_usd"
    resolved_at?: ISO8601;
    actual_outcome?: string;
    dispute_id?: string;
  };
  
  // Engagement
  stakes: {
    on_correct: number; // SOL staked on correct
    on_incorrect: number; // SOL staked on incorrect
  };
  
  // Metadata
  created_at: ISO8601;
  tx_signature: string; // Creation transaction
}
```

## Score Computation

```typescript
interface ScoreComputation {
  analyst_id: string;
  computed_at: ISO8601;
  version: string; // "v1.2.0"
  
  // Input snapshot
  input_hash: string; // SHA256 of prediction set
  prediction_count: number;
  time_window: TimeWindow;
  
  // Computed scores
  raw_accuracy: number;
  calibration_score: number;
  volatility_index: number;
  risk_adjusted_score: number;
  overall_credibility: number;
  
  // Calibration breakdown (for charts)
  calibration_buckets: CalibrationBucket[];
  
  // Verification
  merkle_root: string;
  computation_proof: string;
  anchor_tx?: string; // Periodic on-chain commitment
}

interface CalibrationBucket {
  range: string; // "60-70%"
  expected_accuracy: number; // 65
  actual_accuracy: number; // 62.3
  sample_size: number; // 23
}
```

## Staking Position

```typescript
interface StakingPosition {
  id: string;
  analyst_id: string;
  staker_wallet: PublicKey;
  staked_amount_sol: number;
  staked_at: ISO8601;
  unlocked_at?: ISO8601;
  unrealized_pnl: number;
  locked_until?: ISO8601;
}
```

## Application

```typescript
interface Application {
  id: string; // "app_abc123"
  pseudonym: string;
  wallet: PublicKey;
  domains: Domain[];
  methodology: string;
  experience_years: number;
  social_links: SocialLinks;
  sample_prediction: {
    type: PredictionType;
    title: string;
    confidence: number;
    reasoning: string;
  };
  posting_frequency: PostingFreq;
  self_stake_commitment: boolean;
  status: "pending" | "approved" | "rejected";
  submitted_at: ISO8601;
  reviewed_at?: ISO8601;
  reviewer_notes?: string;
}
```

## Types

```typescript
type Domain = "BTC" | "ETH" | "Macro" | "DeFi" | "Events" | "Altcoins";
type AnalystStatus = "active" | "inactive" | "pending" | "suspended";
type PredictionType = "price" | "binary" | "range";
type PostingFreq = "daily" | "weekly" | "biweekly" | "monthly";
type TimeWindow = "30d" | "90d" | "all_time";

interface SocialLinks {
  twitter?: string;
  substack?: string;
  website?: string;
  github?: string;
}
```

