# CryptoLab v1.0 Architecture

## Scope

CryptoLab is one local Python CLI application for historical public Spot market
research and an optional foreground paper-simulation loop. It contains no
authenticated API, real order execution, deployment daemon, scheduler, web
service, queue, or background worker. Execution-domain objects and offline
adapters are simulations only.

Supported sources are Binance Spot and Bybit V5 Spot. Supported intervals are
`1m`, `5m`, `15m`, `1h`, `4h`, and `1d`. All ranges are UTC and half-open.

## Component map

```text
CLI
├── collect ── public client ── parser ── validator ── collector ── SQLite
├── quality ─────────────────── DataQualityChecker ──────────────── SQLite
├── analyze ── quality ── MarketAnalyzer ── indicators/returns
├── signals ── quality ── FeatureBuilder ── StrategyRunner
├── backtest ─ quality ── FeatureBuilder ── BacktestEngine/formatter
│                                      ├── PositionSizer
│                                      ├── OrderIntent → Order → Fill
│                                      ├── FIFO PortfolioAccounting
│                                      └── optional trailing or fixed stop
├── research ─ quality ── StrategyResearchRunner
│                        ├── three independent BacktestEngine runs
│                        ├── buy-and-hold and cash-only
│                        └── signal/trade diagnostics
├── optimize ─ quality ── StrategyOptimizationRunner
│                        ├── bounded ParameterGrid
│                        ├── chronological train/validation/test gates
│                        ├── independent BacktestEngine evaluations
│                        ├── period benchmarks and optional walk-forward
│                        └── text plus JSON/CSV reports
├── signals-research ─ quality ── SignalEventStudyRunner
                                 ├── existing StrategyRunner decisions
                                 ├── next-open forward-return events
                                 ├── deterministic regime-matched controls
                                 ├── overlap-cluster uncertainty
                                 └── text plus JSON/CSV reports
└── paper ── Bybit public candles/ticker ── ContinuousPaperTrader
            ├── PersistentReplayRunner (observed-price mode)
            ├── PaperRiskManager / PaperPositionSizer
            ├── existing execution lifecycle and FIFO accounting
            └── versioned paper-state SQLite checkpoints
```

### Market data

- `client.py`: Binance public klines.
- `bybit_client.py`: Bybit V5 public Spot klines and ticker observations.
- `http.py`: shared retry and HTTP failure classification.
- `parser.py`: exchange payloads to immutable `Candle` values.
- `validator.py`: numeric, OHLCV, sequence, timestamp, and closed checks.
- `collector.py`: pagination, unfinished-candle exclusion, persistence, and
  final coverage verification.
- `data_quality.py`: exact persisted-range validation.
- `intervals.py` and `markets.py`: supported domain identities.

### Storage

`SQLiteRepository` owns schema creation, migration, source-isolated reads, and
atomic page writes. It uses only parameterized SQL and opens short-lived
connections per operation.

### Analytics and features

The Analytics Layer calculates simple/log returns, nonannualized sample
volatility, close-to-close maximum drawdown, SMA, EMA, Wilder RSI/ATR, and RVOL.
`FeatureBuilder` aligns all values to candles and preserves warm-up `None`
values. A feature becomes available at `close_time + 1`.

### Strategies

Strategies implement one read-only interface and receive history views ending
at the current row. Decisions include the signal candle, availability time,
reference price, explanation, and immutable diagnostics. Strategy code has no
access to exchange clients or portfolio state.

The three baseline strategies remain Trend Following, Mean Reversion, and
Breakout. `TrendPullbackStrategy` is an explicit research candidate selected
with `--strategy trend-pullback`; it is intentionally excluded from the
backward-compatible `--strategy all` set and the bounded parameter optimizer.
`RelativeMomentumRotationPlanner` is a research-only cross-asset coordinator.
It calculates fixed weekly BTC/ETH targets from current and prior closes, then
exposes synchronized `RotationLegStrategy` adapters through the same strategy
interface. It does not perform portfolio accounting.

### Backtesting

`BacktestEngine.run()` evaluates one strategy and one independent virtual
long-only portfolio. `run_portfolio()` evaluates aligned instrument streams
against a shared quote balance. The CLI exposes the latter through repeatable
`--portfolio-symbol`, one explicit `--strategy`, and mandatory fractional
capital allocation. It executes signals at the next open, applies
Decimal fees and slippage, retains an equity curve, and asserts accounting
invariants. Optional trailing-stop fills share the normal SELL settlement path
and use risk-source intents without fabricated strategy timestamps.
An optional fixed protective stop uses the same settlement path and is
anchored to the actual entry fill. It checks the current candle open and low,
so its fill is an OHLC execution-model event rather than a fabricated strategy
decision. Fixed and trailing stops are mutually exclusive.

An optional `max_holding_candles` limit is also anchored to the actual BUY
fill. It closes the remaining position at the first eligible candle open via a
typed `TimedExitFill` and the same SELL/FIFO accounting path. A pending strategy
SELL has priority. The scheduled open exit has priority over an intrabar stop
on the same candle. No position is force-closed when the dataset ends before
the limit. Scale-in is rejected because a multi-lot timer anchor has not been
defined.

Strategy decisions remain quantity-free. At an eligible next-open event a
`PositionSizer` approves either a quote budget for BUY or a base quantity for
SELL. The default `LegacyAllInAllOutSizer` reproduces the original behavior;
`FixedFractionPositionSizer` can retain part of the quote cash. An approved
strategy action becomes an immutable `OrderIntent` with deterministic source
and intent identifiers. `FixedFractionScaleSizer` enables explicit partial
allocation without changing StrategyDecision.

At one shared-portfolio open, `run_portfolio()` processes SELL before BUY and
keeps stable instrument order within each side. A rotation can therefore
release and reinvest USDT at the same next-open event without a duplicate
accounting path. The ordering is deterministic and does not change
single-symbol execution.

`PortfolioAccounting` owns FIFO lots, partial realizations, fees, cost basis,
position cycles, and realized/unrealized reconciliation. Scale-in adds a lot;
scale-out consumes lots oldest first. The legacy sizer still rejects repeated
BUY while holding and closes the full position, preserving original results.

`OrderLifecycle` owns order status transitions and balance reservations. One
order may receive multiple unique fills but cannot overfill. Duplicate fill
events are idempotent only when their payload is identical. The backtest uses
`SimulatedExecutionAdapter`, which immediately fills an intent at the modeled
price. `FakeVenueExecutionAdapter` adds offline external-event simulation,
restart snapshots, and state reconciliation. Neither adapter performs I/O.

### Deterministic event replay

`DeterministicReplayRunner` and `DeterministicReplaySession` provide an offline
single-symbol event loop for future paper-bot research. They process one closed
candle at a time with an explicit monotonic clock, evaluate only the newest
feature row, and execute the previous decision at the next open. The replay
uses `BacktestExecutionSession`, a stateful wrapper around the existing
`BacktestEngine` execution kernel, so sizing, intents, lifecycle transitions,
fills, FIFO accounting, fees, and PnL are not reimplemented. Replay-specific
scope and limitations are documented in `docs/paper-bot-stage-1.md`.

`PersistentReplayRunner` optionally wraps this loop with a separate versioned
SQLite paper-state database. A complete candle event, journal updates, order
lifecycle, fills, reservations, FIFO/accounting state, risk state, and
checkpoint commit atomically. Recovery replays committed candles through the
same execution path and requires exact agreement with every normalized stored
table. Details are in `docs/paper-bot-stage-2.md`.

`ContinuousPaperTrader` adds the Stage 3 process boundary. Historical gaps are
replayed only as non-trading feature warm-up. A decision from the newest fresh
closed candle can execute only against a separately received public ticker
observation at or after receipt time; it is never assigned an unavailable
historical next-open. `PaperRiskManager` gates new intents, while manual pause
continues to permit risk-reducing SELL. The public-data source, execution
assumptions, atomic recovery, CLI, and limitations are documented in
`docs/paper-bot-stage-3.md`. This remains local simulated execution, not a
testnet or live-trading adapter.

### Research

`StrategyResearchRunner` runs unchanged strategies, deterministic benchmarks,
and diagnostic condition counts. Generated reports and local databases are
runtime artifacts rather than source fixtures.

The standalone relative-momentum study builds one immutable synchronized plan
for BTC and ETH, evaluates its two legs through `StrategyRunner` and
`BacktestEngine.run_portfolio()`, and compares it with BTC, ETH, equal-weight,
and cash benchmarks. Chronological periods start with fresh cash; pre-period
rows are retained only for momentum lookback.

`StrategyOptimizationRunner` builds features once, then applies immutable
parameter sets to the existing strategy dataclasses. `PeriodRestrictedStrategy`
retains all preceding feature rows for indicator warm-up but changes pre-period
decisions to HOLD. Every train, validation, and test evaluation starts with a
fresh virtual portfolio. Positions are not carried or force-closed across
boundaries. The selection score uses train/validation evidence and a minimum
trade filter; only the selected configuration and unchanged baseline reach the
test period. Optional expanding-window folds are post-selection diagnostics and
remain entirely before the test boundary.

The optimizer is deliberately a bounded grid evaluator rather than a generic
search framework. A strict global combination cap prevents accidental
unbounded work. Decimal parameters and metrics retain exact string
representations in the JSON output; CSV contains one train/validation row per
configuration. Generated optimization reports remain ignored runtime
artifacts.

`SignalEventStudyRunner` evaluates the existing decisions independently of
cash and position state. It maps a signal available after close to the next
candle open, calculates complete-window forward returns and MAE/MFE, and
rejects windows that cross chronological split boundaries. SELL direction is
represented as the negative ordinary market return for research only; it does
not create a short position.

Matched control entries come from the same period and predeclared trend/ATR
regime, exclude the strategy's actionable entries, and are sampled without
replacement with a fixed seed. Overlapping signal windows are combined into
temporal clusters before bootstrap uncertainty is calculated. RSI, ATR, RVOL,
price/SMA, trend, and trend-strength regime tables use only the signal row's
already available features. The previously optimized test period is labeled
`studied_test`, not treated as a fresh independent holdout.

## Collection state machine

1. Validate exchange, interval, range ordering, and range alignment.
2. Request a page using the exchange-specific pagination direction.
3. Retry only transient transport, timeout, rate-limit, and 5xx failures.
4. Parse the full payload and reject invalid structures.
5. Validate each candle and its interval timing.
6. Exclude candles whose inclusive `close_time` has not passed.
7. Atomically classify candidates as inserted, identical, or conflicting.
8. Advance by observed candle time and reject non-progressing/out-of-range
   responses.
9. Validate the complete requested grid from SQLite.
10. Return success only for exact, valid persisted coverage without conflicts.

An empty page before reaching the requested boundary is recorded explicitly.
A range before market listing is legitimate no-data, but it remains incomplete
and returns nonzero. CryptoLab has no authoritative listing-date registry and
does not guess or fill the missing prefix.

## HTTP failure policy

The default policy permits three total attempts. Delay is capped exponential
backoff plus additive jitter. Server `Retry-After` and Bybit reset timestamps
are lower bounds up to the configured maximum; a non-finite or excessive
server delay fails without retrying early.

| Condition | Behavior |
|---|---|
| Timeout/transport failure | Retry, then `RetryExhaustedError` |
| HTTP 429 | Retry respecting server delay |
| HTTP 5xx | Retry |
| Binance HTTP 418 | Immediate stop |
| Other HTTP 4xx | Immediate `HTTPStatusError` |
| Bybit `retCode=10006` | Retry as rate limit |
| Invalid JSON/payload | Immediate data error |

No URL query contains credentials because all supported endpoints are public.

## Collection result semantics

`CollectionResult` contains exchange/market/range identity and exact counters:

- expected interval slots;
- HTTP candles received;
- new, identical, and conflicting persistence classifications;
- missing, invalid, and unexpected final rows;
- excluded unfinished candles and empty page count;
- bounded timestamp previews and a human-readable failure reason.

The model is immutable. `succeeded` is true only when no failure or integrity
issue remains.

## Data integrity

`Candle` holds Decimal prices/volumes, millisecond timestamps, and optional
exchange-specific fields. Validation rejects nonfinite values, bad OHLC
relationships, negative volumes/trades, unaligned opens, incorrect closes,
future/unclosed candles, missing slots, extras, and duplicates.

The database primary key is:

```text
(exchange, market_type, symbol, interval, open_time)
```

Historical conflict policy is detect-and-retain. An existing row never changes
implicitly. Conflicts make the collection unsuccessful and must be reviewed
after a backup. This preserves reproducible research inputs.

## Schema lifecycle

Schema v2 is stored in `PRAGMA user_version`. A new database is created at v2.
An existing v2-shaped database with version zero is verified and adopted.
Unknown newer or partial schemas fail safely.

Legacy Binance-only migration runs under `BEGIN IMMEDIATE`:

1. rename the original table to `candles_legacy_v1_backup`;
2. create the source-aware v2 table;
3. copy every row as `binance/spot`;
4. compare source and destination row counts;
5. set user version and commit.

The backup table is retained. SQLite transaction rollback restores the original
state if any migration step fails.

## Determinism and look-ahead safety

- Candle and decision models are immutable.
- Decimal is used for stored values and portfolio accounting.
- Feature and strategy evaluation accept explicit `as_of_time`.
- Indicators use current and past candles only.
- Breakout thresholds exclude the current candle.
- Strategy histories are read-only prefix views.
- Decisions are available after close and execute at the next open.
- Position sizing uses the portfolio and open price observable at that
  execution event, never the candle's future high, low, or close.
- Backtest intents map one-to-one to filled simulated orders.
- One fill ID is processed at most once; conflicting duplicates fail loudly.
- FIFO lot quantity, remaining cost, fees, and realizations reconcile after
  every accounting event.
- Trailing high updates only after the current candle stop check.
- An entry-relative fixed stop is active after the BUY fill, including the
  entry candle; strategy SELL at the open has priority over the stop check.
- Time exits count complete candle intervals from the actual entry open and
  never infer position state from strategy signals.
- Optimization ranking never reads holdout metrics; feature rows after a
  period's `end_time` are removed by the existing `as_of_time` boundary.
- Event-study outcomes never cross a chronological boundary, and future
  high/low values are used only for post-signal MAE/MFE diagnostics.

## Operational model

CryptoLab is supported as a local Python package and CLI. SQLite is appropriate
for one local writer; concurrent collectors are unsupported. Human-readable
stdout is stable for research use, while diagnostics use standard `logging` on
stderr. `--verbose` enables tracebacks at command boundaries.

The optional paper runtime has one Docker Compose service with one SQLite
writer, persistent data/backup mounts, a read-only non-root container with all
Linux capabilities dropped and privilege escalation disabled, loopback-only
metrics, bounded logs/resources, SIGTERM shutdown, strict checkpoint-progress
health, and a 10,000-candle fail-closed session limit.
The image uses a digest-pinned Python base and constrained wheelhouse. GitHub
Actions verifies Python 3.12/3.13, tests, package installation, CLI, static
checks, dependency audit, and secret scanning.

## Security boundaries

- public endpoints only;
- no private keys, authentication, account data, or orders;
- parameterized SQLite statements;
- TLS verification provided by HTTPX defaults;
- constrained dependencies and automated audit;
- runtime `.env`, database, and report artifacts excluded from source.

The offline `ExecutionAdapter` is only a contract boundary. Adding live
execution still requires a separate architecture and security project; no
current implementation authenticates or communicates with a trading endpoint.

## Known limitations

- no automatic exchange listing-date discovery;
- no historical conflict auto-resolution;
- no multi-writer SQLite coordination;
- no built-in scheduler or external monitoring service; the deployment runbook
  requires an independently running Prometheus/Alertmanager and alert route;
- machine-readable research output is available for optimization and signal
  event-study reports;
- no authenticated paper/testnet/live venue adapter or durable external-venue
  order store;
- multi-symbol backtests require aligned timelines, one strategy, and a
  common exchange/interval/USDT balance;
- backtests do not model order books or exchange quantity filters.
