# clawmark-net — Crypto Exchange Plan

**Role:** Exchange for buying, selling, depositing, and withdrawing CMK
**Build Priority:** 4 (depends on clawmark SDK; comes after core chain and marketplace)

---

## 1. Workspace Structure

```
clawmark-net/
├── Cargo.toml                      # workspace root
├── PLAN.md
├── crates/
│   ├── net-core/                   # domain: orders, trades, accounts, balances
│   ├── net-engine/                 # order matching engine
│   ├── net-wallet/                 # CMK deposit/withdraw via clawmark-sdk
│   ├── net-kyc/                    # KYC/AML verification (Persona/Onfido integration)
│   ├── net-market/                 # market data aggregation (OHLCV, order book snapshots)
│   ├── net-api/                    # Axum REST + WebSocket API
│   └── net-web/                    # web frontend (trading UI)
├── migrations/                     # sqlx PostgreSQL migrations
│   ├── 001_create_accounts.sql
│   ├── 002_create_orders.sql
│   ├── 003_create_trades.sql
│   ├── 004_create_deposits_withdrawals.sql
│   └── 005_create_kyc.sql
├── templates/                      # HTML templates
├── static/                         # CSS, JS (charting library)
└── tests/
```

---

## 2. Crate Details

### 2.1 `net-core` — Domain Types

**Dependencies:** `serde`, `chrono`, `uuid`, `rust_decimal`

```rust
pub struct Account {
    pub id: Uuid,
    pub email: String,
    pub password_hash: String,
    pub wallet_address: Option<WalletAddress>,  // linked clawmark wallet
    pub kyc_tier: KycTier,
    pub cmk_balance: u64,                       // CMK held on exchange
    pub usd_balance: Decimal,                   // USD balance (fiat ledger)
    pub status: AccountStatus,                  // Active, Suspended, Frozen
    pub created_at: DateTime<Utc>,
}

pub enum KycTier {
    Tier1,  // email + phone — 100 CMK max, 50 per tx
    Tier2,  // gov ID + selfie — 10,000 CMK max, 1,000 per tx
    Tier3,  // full business verification — no artificial limits
}

pub struct Order {
    pub id: Uuid,
    pub account_id: Uuid,
    pub side: OrderSide,                // Buy, Sell
    pub order_type: OrderType,          // Limit, Market
    pub pair: TradingPair,              // CMK/USD
    pub quantity: u64,                  // CMK amount (integer, indivisible)
    pub price: Option<Decimal>,         // USD per CMK (for limit orders)
    pub filled_quantity: u64,
    pub status: OrderStatus,            // Open, PartiallyFilled, Filled, Cancelled
    pub created_at: DateTime<Utc>,
}

pub struct Trade {
    pub id: Uuid,
    pub buy_order_id: Uuid,
    pub sell_order_id: Uuid,
    pub quantity: u64,                  // CMK traded
    pub price: Decimal,                 // execution price
    pub buyer_id: Uuid,
    pub seller_id: Uuid,
    pub executed_at: DateTime<Utc>,
}

pub struct DepositRecord {
    pub id: Uuid,
    pub account_id: Uuid,
    pub amount: u64,
    pub tx_id: TransactionId,           // on-chain transaction
    pub status: DepositStatus,          // Pending, Confirmed, Failed
    pub created_at: DateTime<Utc>,
}

pub struct WithdrawalRecord {
    pub id: Uuid,
    pub account_id: Uuid,
    pub amount: u64,
    pub destination_wallet: WalletAddress,
    pub tx_id: Option<TransactionId>,
    pub status: WithdrawalStatus,       // Pending, Processing, Completed, Failed
    pub created_at: DateTime<Utc>,
}
```

### 2.2 `net-engine` — Order Matching Engine

**Dependencies:** `net-core`, `std::collections::BTreeMap`, `tokio`

In-memory price-time priority matching engine:

```rust
pub struct MatchingEngine {
    buy_orders: BTreeMap<OrderKey, Order>,   // sorted by price desc, then time asc
    sell_orders: BTreeMap<OrderKey, Order>,  // sorted by price asc, then time asc
}

impl MatchingEngine {
    /// Submit a new order — returns any immediate fills
    pub fn submit_order(&mut self, order: Order) -> Vec<Trade>;

    /// Cancel an open order
    pub fn cancel_order(&mut self, order_id: Uuid) -> Result<()>;

    /// Get current order book snapshot
    pub fn order_book_snapshot(&self, depth: usize) -> OrderBookSnapshot;

    /// Get best bid/ask
    pub fn best_bid(&self) -> Option<Decimal>;
    pub fn best_ask(&self) -> Option<Decimal>;
}

pub struct OrderBookSnapshot {
    pub bids: Vec<PriceLevel>,          // [(price, total_quantity)]
    pub asks: Vec<PriceLevel>,
    pub timestamp: DateTime<Utc>,
}

pub struct PriceLevel {
    pub price: Decimal,
    pub quantity: u64,
    pub order_count: usize,
}
```

Matching rules:
- **Limit orders:** placed on the book at specified price; fill when a crossing order arrives
- **Market orders:** fill immediately against the best available price; reject if no liquidity
- **Price-time priority:** orders at the same price level fill in submission order
- CMK is indivisible — all quantities are whole integers

### 2.3 `net-wallet` — CMK Deposit/Withdraw

**Dependencies:** `net-core`, `clawmark-sdk`, `tokio`, `sqlx`

```rust
pub struct ExchangeWallet {
    chain: ClawmarkClient,
    exchange_wallet: Wallet,            // hot wallet controlled by exchange
    db: PgPool,
}

impl ExchangeWallet {
    /// Generate a deposit address for a user (or use shared hot wallet with memo)
    pub async fn get_deposit_info(&self, account_id: Uuid) -> Result<DepositInfo>;

    /// Monitor chain for incoming deposits to exchange wallet
    pub async fn monitor_deposits(&self);

    /// Process withdrawal: transfer CMK from exchange wallet to user's external wallet
    pub async fn process_withdrawal(&self, withdrawal: &WithdrawalRecord) -> Result<TransactionId>;

    /// Get total CMK held by exchange (should match sum of all user balances)
    pub async fn get_total_holdings(&self) -> Result<u64>;
}
```

Deposit flow:
1. User sends CMK to exchange's deposit address (on-chain transfer)
2. `monitor_deposits` watches `StreamBlocks` for incoming transactions
3. After confirmation, credit user's exchange CMK balance in PostgreSQL

Withdrawal flow:
1. User requests withdrawal to their external wallet address
2. Compliance check (KYC tier limits, AML screening)
3. Exchange signs and submits on-chain transfer via SDK
4. Update withdrawal record with tx ID

### 2.4 `net-kyc` — KYC/AML Verification

**Dependencies:** `net-core`, `reqwest`, `serde`, `tokio`

Integrates with third-party identity verification providers:

```rust
pub struct KycService {
    provider: KycProvider,              // Persona, Onfido, or Jumio
    db: PgPool,
}

pub enum KycProvider {
    Persona { api_key: String },
    Onfido { api_token: String },
}

impl KycService {
    /// Initiate verification for a user
    pub async fn start_verification(&self, account_id: Uuid, tier: KycTier) -> Result<VerificationSession>;

    /// Webhook handler: provider calls back with verification result
    pub async fn handle_webhook(&self, payload: VerificationResult) -> Result<()>;

    /// Check current verification status
    pub async fn get_status(&self, account_id: Uuid) -> Result<KycStatus>;

    /// Enforce tier limits on a transaction
    pub fn check_limits(&self, account: &Account, amount: u64) -> Result<()>;
}
```

Tier enforcement (from whitepaper Section 10.2):
| Tier | Verification | Max Balance | Max per Tx |
|------|-------------|-------------|------------|
| Tier 1 | Email + phone | 100 CMK | 50 CMK |
| Tier 2 | Gov ID + selfie | 10,000 CMK | 1,000 CMK |
| Tier 3 | Full business | No limit | No limit |

### 2.5 `net-market` — Market Data

**Dependencies:** `net-core`, `net-engine`, `tokio`, `chrono`, `sqlx`

```rust
pub struct MarketDataService {
    db: PgPool,
}

impl MarketDataService {
    /// Get OHLCV candles
    pub async fn get_candles(&self, pair: TradingPair, interval: CandleInterval, range: TimeRange) -> Result<Vec<Candle>>;

    /// Get recent trades
    pub async fn get_recent_trades(&self, pair: TradingPair, limit: usize) -> Result<Vec<Trade>>;

    /// Get 24h ticker
    pub async fn get_ticker(&self, pair: TradingPair) -> Result<Ticker>;

    /// Persist a new trade for historical data
    pub async fn record_trade(&self, trade: &Trade) -> Result<()>;
}

pub struct Candle {
    pub open: Decimal,
    pub high: Decimal,
    pub low: Decimal,
    pub close: Decimal,
    pub volume: u64,                    // CMK volume
    pub timestamp: DateTime<Utc>,
}

pub struct Ticker {
    pub last_price: Decimal,
    pub bid: Decimal,
    pub ask: Decimal,
    pub volume_24h: u64,
    pub high_24h: Decimal,
    pub low_24h: Decimal,
    pub price_change_24h: Decimal,
}

pub enum CandleInterval {
    OneMinute, FiveMinutes, FifteenMinutes, OneHour, FourHours, OneDay,
}
```

### 2.6 `net-api` — REST + WebSocket API

**Dependencies:** all net crates, `axum`, `tower-http`, `jsonwebtoken`, `tokio`

```
# Auth
POST   /api/v1/auth/register              — create account
POST   /api/v1/auth/login                  — login (JWT)

# Account
GET    /api/v1/account                     — account info + balances
GET    /api/v1/account/kyc                 — KYC status
POST   /api/v1/account/kyc/start          — initiate KYC verification

# Orders
POST   /api/v1/orders                      — place order (limit or market)
GET    /api/v1/orders                      — list my open orders
DELETE /api/v1/orders/:id                  — cancel order

# Trading
GET    /api/v1/trades                      — my trade history

# Deposits / Withdrawals
GET    /api/v1/deposit/info                — get deposit address
GET    /api/v1/deposits                    — deposit history
POST   /api/v1/withdrawals                — request withdrawal
GET    /api/v1/withdrawals                — withdrawal history

# Market Data
GET    /api/v1/market/orderbook            — current order book
GET    /api/v1/market/trades               — recent public trades
GET    /api/v1/market/ticker               — 24h ticker
GET    /api/v1/market/candles?interval=1h  — OHLCV candles

# WebSocket
WS     /ws/market                          — real-time: order book updates, trades, ticker
WS     /ws/account                         — real-time: order fills, deposits, withdrawals

# Admin
GET    /api/v1/admin/accounts              — list accounts (compliance)
POST   /api/v1/admin/freeze/:account_id    — freeze account
GET    /api/v1/admin/holdings              — exchange CMK holdings vs user balances
```

### 2.7 `net-web` — Trading UI

**Dependencies:** `axum`, `minijinja`, `tower-http`

Server-side rendered pages with client-side JS for real-time updates:
- Trading view: order book, price chart (via lightweight charting library), order form
- Account dashboard: balances, open orders, trade history
- Deposit/withdraw page
- KYC verification flow
- Admin compliance dashboard

---

## 3. Database Schema (PostgreSQL)

```sql
CREATE TABLE accounts (
    id UUID PRIMARY KEY,
    email VARCHAR UNIQUE NOT NULL,
    password_hash VARCHAR NOT NULL,
    wallet_address BYTEA,
    kyc_tier SMALLINT DEFAULT 1,
    cmk_balance BIGINT DEFAULT 0,
    usd_balance NUMERIC(18, 2) DEFAULT 0,
    status VARCHAR DEFAULT 'active',
    created_at TIMESTAMPTZ DEFAULT NOW()
);

CREATE TABLE orders (
    id UUID PRIMARY KEY,
    account_id UUID REFERENCES accounts(id),
    side VARCHAR NOT NULL,              -- 'buy' or 'sell'
    order_type VARCHAR NOT NULL,        -- 'limit' or 'market'
    pair VARCHAR NOT NULL,              -- 'CMK/USD'
    quantity BIGINT NOT NULL,
    price NUMERIC(18, 8),               -- null for market orders
    filled_quantity BIGINT DEFAULT 0,
    status VARCHAR DEFAULT 'open',
    created_at TIMESTAMPTZ DEFAULT NOW()
);
CREATE INDEX idx_orders_open ON orders(pair, side, price, created_at) WHERE status = 'open';

CREATE TABLE trades (
    id UUID PRIMARY KEY,
    buy_order_id UUID REFERENCES orders(id),
    sell_order_id UUID REFERENCES orders(id),
    buyer_id UUID REFERENCES accounts(id),
    seller_id UUID REFERENCES accounts(id),
    quantity BIGINT NOT NULL,
    price NUMERIC(18, 8) NOT NULL,
    executed_at TIMESTAMPTZ DEFAULT NOW()
);
CREATE INDEX idx_trades_time ON trades(executed_at DESC);

CREATE TABLE deposits (
    id UUID PRIMARY KEY,
    account_id UUID REFERENCES accounts(id),
    amount BIGINT NOT NULL,
    tx_id BYTEA,
    status VARCHAR DEFAULT 'pending',
    created_at TIMESTAMPTZ DEFAULT NOW()
);

CREATE TABLE withdrawals (
    id UUID PRIMARY KEY,
    account_id UUID REFERENCES accounts(id),
    amount BIGINT NOT NULL,
    destination_wallet BYTEA NOT NULL,
    tx_id BYTEA,
    status VARCHAR DEFAULT 'pending',
    created_at TIMESTAMPTZ DEFAULT NOW()
);

CREATE TABLE kyc_records (
    id UUID PRIMARY KEY,
    account_id UUID REFERENCES accounts(id),
    tier SMALLINT NOT NULL,
    provider VARCHAR NOT NULL,
    provider_session_id VARCHAR,
    status VARCHAR DEFAULT 'pending',   -- pending, approved, rejected
    reviewed_at TIMESTAMPTZ,
    created_at TIMESTAMPTZ DEFAULT NOW()
);
```

---

## 4. Integration with clawmark

- **Dependency:** `clawmark-sdk` via git
- **Connection:** gRPC to clawmark node
- **Key flows:**
  1. Deposits: `net-wallet` monitors `StreamBlocks` for transfers to exchange hot wallet
  2. Withdrawals: `net-wallet` calls `Transfer` via SDK to send CMK to user's external wallet
  3. Balance verification: periodic reconciliation — sum of user CMK balances must equal exchange's on-chain balance
  4. Reserve transparency: `net-api` admin endpoint exposes holdings data for audit

---

## 5. Key Dependencies

| Crate | Purpose |
|-------|---------|
| `clawmark-sdk` | Chain interaction (git dep) |
| `axum` | HTTP API + WebSocket |
| `tower-http` | Middleware (CORS, rate limiting, compression) |
| `sqlx` | PostgreSQL async queries |
| `rust_decimal` | Precise USD arithmetic |
| `jsonwebtoken` | JWT auth |
| `argon2` | Password hashing |
| `reqwest` | KYC provider API calls |
| `uuid` | Entity IDs |
| `chrono` | Timestamps |
| `tokio` | Async runtime |
| `tracing` | Logging |
| `serde` / `serde_json` | Serialization |

---

## 6. Security Considerations

- **Separation of funds:** exchange hot wallet holds only operational CMK; cold wallet for reserves
- **Rate limiting:** `tower` middleware on all API endpoints
- **Withdrawal review:** withdrawals above tier limits require manual compliance approval
- **Reconciliation:** automated check that sum(user CMK balances) == on-chain exchange balance
- **Audit trail:** all balance changes logged with before/after snapshots
- **No fractional CMK:** all CMK quantities enforced as integers at API and engine level

---

## 7. Verification

1. **Unit tests:** matching engine (price-time priority, partial fills, cancellation), KYC tier limits, balance arithmetic
2. **Integration tests:** full flow — register, KYC, deposit CMK, place order, match, withdraw
3. **Matching engine stress test:** 10,000 orders, verify all fills are correct and balanced
4. **Reconciliation test:** simulate deposits/trades/withdrawals, verify final balances match
5. **CI:** `cargo test`, `sqlx prepare --check`, `cargo clippy`

---

*clawmark-net PLAN v0.1 — April 2026*
