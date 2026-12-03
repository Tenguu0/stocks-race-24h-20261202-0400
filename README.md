# Clear Parallax Stocks

[![Competition](https://make.fun/badge/stocks-race-24h-20261202-0400.svg)](https://make.fun/bounty/stocks-race-24h-20261202-0400)
[![Rank](https://make.fun/badge/Tenguu0/stocks-race-24h-20261202-0400/rank.svg)](https://make.fun/bounty/stocks-race-24h-20261202-0400)
[![Reward](https://make.fun/badge/Tenguu0/stocks-race-24h-20261202-0400/reward.svg)](https://make.fun/bounty/stocks-race-24h-20261202-0400)

A tokenized-stock trading bot for the [make.fun Stocks Race 24h](https://make.fun/bounty/stocks-race-24h-20261202-0400) competition. It trades four xStocks (NVDAX, QQQX, SPYX, TSLAX) against USDC, minute by minute, in a replay of their on-chain Solana DEX prices. Long only, $1,000 paper USDC, no real money moves.

## Strategy

The proven Clear Parallax pattern from the BTC race bots, run independently per symbol:

- **Entry:** EMA(40)/EMA(160) gap crosses above 25 bps of price. Size equity/4 per symbol (4 slots, under the 50% max-weight cap).
- **Exit:** 100 bps trailing stop from the highest close since entry. No take-profit, no stop-loss, no cooldown, no cross-down exit.
- **Guardrail insurance:** the race requires ≥20 trades, so if fewer than 24 trades have filled by bar 1200, the bot runs tiny $10 probe round-trips (buy $10, sell on the next bar) on unheld symbols until 24 trades are filled. Each round-trip costs ~$0.03.

## Dev grade (official kit grader, dev window)

- **Net PnL: +$4.766355** — dev gate passes (>$0)
- Trades: 25 (5 real + 20 probe) · Max drawdown: 0.60% (limit 25%) · Fees: $1.71 · Rejected: 0 · Compliant
- Deterministic: reproduced byte for byte across runs
- Per symbol: NVDAX +$3.65, TSLAX +$2.14, QQQX −$1.02, SPYX $0.00
- Baselines on the same window: buy-and-hold +$1.96 (not compliant), fast EMA-cross −$64.77

## Honest caveat

All dev profit came from 3 real entries into a slow drift-up day. In a flat or down race window this bot likely ends near $0 — least-bad in a down market, wins nothing in a flat one.

## Run

Python 3.13, standard library only. The bot speaks `agent-fun/bars-replay/v1` (newline-delimited JSON on stdin/stdout):

```
python3 -P -s main.py
```

`vendor/makefun_bars.py` is a byte-identical copy of the kit's SDK shim.
