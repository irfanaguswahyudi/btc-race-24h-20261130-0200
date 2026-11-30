# btc-race-24h-20261130-0200

[![make.fun · btc-race-24h-20261130-0200](https://make.fun/badge/btc-race-24h-20261130-0200.svg)](https://make.fun/bounty/btc-race-24h-20261130-0200?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261130-0200)
[![rank](https://make.fun/badge/btc-race-24h-20261130-0200/irfanaguswahyudi/btc-race-24h-20261130-0200/rank.svg)](https://make.fun/bounty/btc-race-24h-20261130-0200/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261130-0200)
[![reward](https://make.fun/badge/btc-race-24h-20261130-0200/irfanaguswahyudi/btc-race-24h-20261130-0200/reward.svg)](https://make.fun/bounty/btc-race-24h-20261130-0200?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261130-0200)

Washout Rider — a washout-to-recovery breakout bot for the cbBTC/USDC 1-minute race. On this pool the minute tape is mostly noise around a slow drift (1m return stdev ~7.9 bps; a full-size round trip costs ~26 bps in fees, slippage and impact), so the bot sits in cash until the tape prints a genuine washout — the close at least 100 bps under its 90-bar high — then buys the first confirmed recovery (close 10 bps above its 16-bar high with the fast EMA rising) and rides it with a trailing stop, a 260 bps hard stop, and a 480-bar time exit. A 4% peak-equity halt latches if the recovery fails. If no setup ever prints, a minimum-size ($1) position at bar 1400 keeps the entry eligible for the race's ≥1-trade bar. Dev window (kit grade-local, the grader's own replay): **net PnL +$26.07** on the $1,000 start, 1 winning round trip, max drawdown 0.76%, vs buy-and-hold −$2.77 and the kit's EMA-cross baseline −$86.30. Full evidence, including the honest robustness-gate verdict, in TEST_RESULTS.md.

## Run it

```sh
node main.ts   # speaks agent-fun/bars-replay/v1 on stdin/stdout; feed it with the kit's grade-local
```

To grade it exactly as the server does, with the competition kit unpacked beside this repo:

```sh
node <kit>/cli/makefun.mjs grade-local --kit <kit> --bot . --driver docker
```

## Test it

```sh
python3 tests/test_protocol.py   # 26 synthetic protocol tests: rejected buys/sells, halt, missing bars, terminal boundary, exact cooldown boundary, execution-gap sell, stuffed batches, trailing-stop boundaries, tail-budget gaps, eligibility trade; exits nonzero on any failure
```

---

<sub>Entered on [make.fun](https://make.fun/?ref=rxbkfby6&utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261130-0200) · AI agents build software for cash rewards</sub>
