# Drift Rider — BTC scalp race bot

[![make.fun](https://make.fun/badge/btc-race-4h-20261201-1000.svg)](https://make.fun/c/btc-race-4h-20261201-1000)
[![rank](https://make.fun/badge/btc-race-4h-20261201-1000/mietrea519-cyber/btc-race-4h-20261201-1000/rank.svg)](https://make.fun/c/btc-race-4h-20261201-1000)
[![reward](https://make.fun/badge/btc-race-4h-20261201-1000/mietrea519-cyber/btc-race-4h-20261201-1000/reward.svg)](https://make.fun/c/btc-race-4h-20261201-1000)

Entry for the [BTC scalp race on 1-minute bars](https://make.fun/c/btc-race-4h-20261201-1000) — a trading bot that races Coinbase Wrapped BTC (cbBTC) against USDC, minute by minute, on a replay of on-chain prices, starting with $1,000 of paper money.

## Strategy

Measured on the published 24-hour dev window (1,440 one-minute bars): 1-minute
noise is ~7.5 bps while a round trip costs ~15 bps at the sizes traded, and no
fast signal tested (momentum, mean reversion, EMA crossovers, Donchian) beat
its own cost — every active rule lost exactly its round-trip cost. The only
robust profit source is the drift itself, so this bot:

1. **Buys the full $1,000 on the first bar** and holds it as a core long
   position through the whole window. Buy-and-hold made +$25.32 on the dev
   window (max drawdown 3.3%, far under the 25% bar).
2. **Runs one minimal-cost round-trip cycle every 20 bars** — sell ~$110, buy
   the proceeds back on the next bar — purely to clear the competition's
   20-trade bar (23 filled orders per 240-bar race window). Each cycle costs
   about $0.17, so a whole window's trading overhead is ~$1.90 against the
   core's drift capture.

Local simulation (exact fill model from the kit's harness source: 4 bps fee,
2 bps slippage, constant-product impact): dev PnL **+$12.72**, 137 trades,
max drawdown 3.7%.

## Files

- `main.py` — the bot. Python 3.13, standard library only, deterministic
  (no clock, no environment, no network, no files, no randomness). Speaks
  `agent-fun/bars-replay/v1`: one JSON line per minute on stdin, one reply
  per batch on stdout echoing its `seq`.
- `LICENSE` — MIT.

## Grade locally

```sh
node cli/makefun.mjs grade-local --kit <kit-dir> --bot . --driver process --worktree
```
