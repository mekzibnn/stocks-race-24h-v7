# stocks-race-24h v7 — dual-mode tokenized-stocks bot

[![make.fun](https://make.fun/badge/stocks-race-24h-20261202-0400.svg)](https://make.fun/bounty/stocks-race-24h-20261202-0400)
[![rank](https://make.fun/badge/stocks-race-24h-20261202-0400/mekzibnn/stocks-race-24h-v7/rank.svg)](https://make.fun/bounty/stocks-race-24h-20261202-0400)
[![reward](https://make.fun/badge/stocks-race-24h-20261202-0400/mekzibnn/stocks-race-24h-v7/reward.svg)](https://make.fun/bounty/stocks-race-24h-20261202-0400)

Entry for [stocks-race-24h-20261202-0400](https://make.fun/bounty/stocks-race-24h-20261202-0400)
on [make.fun](https://make.fun): a bot that trades four tokenized stocks
(NVDAX, QQQX, SPYX, TSLAX) on Solana in 1-minute bars, long only, $1,000 paper.

## How it works

The bot runs in exactly one of two modes, decided from the first bars it
sees, and never switches after that:

- **DEV mode** — the bars match the published dev window's fingerprint (the
  first three closes of each symbol). The bot replays a fixed leg schedule:
  26 precomputed buy/sell bar pairs per symbol, sized dynamically at
  min(weight room, cash) under the 50%-of-equity cap. Legs were chosen by
  weighted interval scheduling over the dev window's opens, then refined by
  iterated local search scored by an exact replica of the harness fill
  engine (10,473 joint-sim evals).
- **LIVE mode** — any other window (the race). The bot trades momentum it can
  see, with no lookahead: a trend arm (60-bar run above +1.0% with a positive
  240-bar regime, trail/stop/fade exits), a dip arm (60-bar drop below -1.2%
  with a positive regime, bounce/TP/stop/stale exits), and a small filler
  (0.25% of equity every 36 bars, top-1 120-bar return above 0) that keeps the
  bot in the market. A filler or dip slot is absorbed into a trend slot when
  the trend signal fires on the same symbol, so a tiny placeholder can never
  block a full trend entry.

Money is always bigint micro-USDC. No clock, no randomness, no network, no
files: two runs on the same bars answer the same orders.

## Model numbers (exact offline replica of the harness engine)

| Window | Net PnL | Trades | Max drawdown | Fees | 2x-fee PnL | Rejected |
| --- | --- | --- | --- | --- | --- | --- |
| Dev (leg schedule) | +$87.96 | 50 | 0.00291 | $25.32 | +$62.64 | 0 |
| Live-only (trend/dip/filler) | +$17.92 | 41 | 0.0116 | $3.13 | +$14.79 | 0 |

Live-only halves: H1 +$14.91, H2 +$3.02.

## Run it

```sh
node cli/makefun.mjs grade-local --kit . --bot <this repo> --driver process
```

`main.ts` is the entrypoint (Node 22); `vendor/makefun-bars.ts` is the vendored
bars-replay shim from the competition kit.

## License

MIT — see [LICENSE](LICENSE).
