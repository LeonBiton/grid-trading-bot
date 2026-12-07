# Grid Trading Bot: ETH/USDC on Uniswap V3 (Arbitrum)

An automated grid-trading bot written in Go. It trades a single pair on-chain on
Uniswap V3 (Arbitrum One), and it runs live with real funds.

The idea behind it is simple. Grid trading makes small, repeatable profits while
price moves sideways. On its own, though, a grid breaks down when the market
trends. This bot adds a **position manager** on top of the grid. When price
leaves the grid's range, the bot doesn't dump the position at a loss. It hands
the position off and manages it with its own take profit and stop loss. Part of
a stopped-out position can be kept as a **long-term holding** that closes only
when it reaches a profit target (for example +15% from entry).

> **Source code is private.** This repository documents the design and shows
> example output. Code access is available on request for hiring purposes.

---

## Highlights

- **~14,000 lines of Go** across the bot, a backtester, a CLI and tooling, plus
  50+ test files, including end-to-end tick tests and concurrency tests.
- **On-chain execution.** Swaps go through Uniswap V3 on Arbitrum using
  `go-ethereum`. Every swap is quoted first and skipped if fees, price impact
  and gas exceed a slippage limit.
- **Position manager with staged stop loss.** When a stop fires, only part of
  the position closes. The rest is kept as a recovery position with its own
  profit target.
- **Market-aware protections:** spike and big-move freezes, per-side cooldowns,
  a rate-limited recentering policy, and catch-up logic, so no level is skipped
  when a freeze lifts.
- **Operations:** config hot-reload, persisted state that survives restarts, a gRPC control
  CLI, Telegram alerts, daily, weekly and monthly PnL reports, and a PID lock.
- **Backtester:** replays historical 1-minute candles through the same strategy
  and sweeps parameter sets to compare configurations.
- **Security:** the private key is never stored in config. It is read from an
  environment variable, and on Windows it is kept encrypted with DPAPI.

---

## How it works

### The grid

The bot places buy levels below a centre price and sell levels above it. The
spacing between levels is configurable and compounds from level to level:

```
  SELL 4:  $2,550.40   (2.62% from centre)
  SELL 3:  $2,525.15   (1.61%)
  SELL 2:  $2,505.11   (0.80%)
  SELL 1:  $2,495.13   (0.40%)
  ════     $2,485.18   ← centre
  BUY  1:  $2,472.77   (0.40%)
  BUY  2:  $2,462.88   (0.80%)
  BUY  3:  $2,443.17   (1.59%)
  BUY  4:  $2,418.74   (2.58%)
```

Levels are direction-aware. A buy level fires only when price **falls through**
it, and a sell level only when price **rises through** it. BUY 3 and SELL 3 are
two halves of one cycle. When both have traded, the cycle closes and the spread
between them, minus fees and gas, is booked as profit.

### When price leaves the range

```mermaid
flowchart LR
    A[Price tick] --> B{Inside grid range?}
    B -- yes --> C[Grid trades level crossings]
    C --> D[Cycle closes: profit booked]
    B -- "no (drift / idle)" --> E[Recenter grid at current price]
    E --> F[Open position handed to Position Manager]
    F --> G{Take profit or stop loss?}
    G -- TP hit --> H[Close position: profit]
    G -- SL hit --> I[Close part now]
    I --> J[Keep the rest as a long-term recovery position]
    J --> K[Close at its profit target, e.g. +15% from entry]
```

When the grid recentres, any open position is handed to the **position
manager** as one aggregated position at its weighted average entry price. The
position manager then gives it a take profit and a stop loss.

**Staged stop loss.** When the stop fires, a configurable share closes
immediately (for example 60%). The remainder becomes a **recovery position**. It
has no stop, and it closes only at its own take profit, for example +15% from
the original entry. This fits a long-term view on crypto: the bot cuts the risk
at the bad moment but still keeps some exposure for the recovery.

### One tick, in order

Every price update runs the same pipeline:

1. **Balance check.** If one side doesn't have enough balance for a trade, it is
   frozen, so no signals are produced for it.
2. **Freeze detection.** A sudden spike or a large move in a rolling window puts
   the grid into *cycle-close only* mode.
3. **Recenter decision.** Recentres on drift or idle time, with a rate limit.
4. **Signal detection.** Level crossings, plus catch-ups for levels skipped
   during a freeze or cooldown.
5. **Execution.** Quote, viability check (fees + price impact + gas), swap,
   then record the trade.
6. **Position manager.** Checks every open position against its take profit and
   stop loss.

### Design decision: rate-limited recentering

Recentering too often makes the grid chase a trending market. So recenters are
capped per time window. But recentering is also the moment a position gets its
stop loss. A naive cap would leave a position unprotected for hours.

The solution separates the two jobs. **The handoff to the position manager
always happens. Only the recenter is rate-limited.** When the limit blocks a
recenter, the position is still protected, and the grid pauses until the limit
resets.

---

## Example output

*Examples are from simulation and illustrative runs.*

**Price check (every tick):**

```
🔍 ETH/USDC $2,458.60 | buy: $2,472.77 🔽 (+0.6%) | PM buy: $2,373.73 (-3.5%)
  | PM SL: $2,554.47 (+3.9%) | grid sell: $2,495.13 (+1.5%) | drift: -1.1%
  | BUY BOOST 6m8s | 15:35:40
```

**A completed cycle:**

```
💰 CYCLE CLOSED — ETH/USDC (level 1)
   Bought:  0.08072 ETH @ $2471.62  ($200.00)
   Sold:    0.08016 ETH @ $2499.22  ($200.37)
   ETH:     +0.00056 ETH
   USDC:    +0.37 USDC
   Fees:    -$0.25
   Net:     +$1.51  (+0.8%)
```

**Rate limit protecting the account in a trending market:**

```
🚫 Recenter rate-limit hit — grid paused, only PM running until reset
   {recenters_in_window: 1, max_per_window: 1, drift: "6.20%",
    limit_resets_in: "3h12m0s"}
```

**Periodic PnL report (excerpt):**

```
  Period ROI (current Day / Week / Month):
    Week:    4 cyc + 0 SL + 1 TP  →  Net +$18.25  (+9.12% per $200 trade)
            from cycles: +0.25 USDC  +0.00313 ETH
            from TP:     +12.10 USDC
```

---

## Architecture

```
cmd/bot          the trading bot (tick loop, execution, shutdown, hot reload)
cmd/cli          control CLI, talks to the bot over gRPC
cmd/backtest     replays historical candles through the strategy
cmd/compare      compares backtest parameter sets
cmd/fetcher      downloads historical OHLCV data

internal/grid       levels, crossing detection, boosts, cooldowns, catch-ups
internal/exchange   live (Uniswap V3) and simulated exchanges, PnL reporting
internal/state      persisted state (JSON, survives restarts)
internal/config     config loading, validation, hot reload
internal/notify     Telegram notifications
internal/backtester backtest engine
positions           position manager (TP, staged SL, recovery positions)
proto               gRPC service definitions
```

The live and simulated exchanges share one interface, so the same strategy code
runs in live trading, in simulation (paper trading), in `dry_run` (the full
flow with no transactions sent), and in the backtester.

## Tech stack

Go · go-ethereum · Uniswap V3 · Arbitrum One · gRPC / Protocol Buffers ·
zap (structured logging) · fsnotify (config hot reload) · TOML · Telegram Bot API

---

## Contact

Leon Biton · [LinkedIn](https://www.linkedin.com/in/leon-biton-1b0b97160/) ·
[GitHub](https://github.com/LeonBiton)

Code walkthrough or repository access available on request.
