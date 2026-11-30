# TEST_RESULTS — btc-race-24h-20261130-0200 (Washout Rider, main.ts)

All runs on the kit's own grader (`node cli/makefun.mjs grade-local --kit <kit>
--bot . --driver process`, kit re-downloaded fresh 2026-11-30) against the
frozen dev window (1,440 one-minute cbBTC bars, $1,000 start). The local
research simulator used for the parameter search reproduces grade-local to
the cent on every strategy cross-checked (buy-and-hold, DipRider port,
Washout Rider), so block/half breakdowns below come from that simulator at
identical values.

## Headline (official grade-local, final package)

| Entry | Net PnL | Trades | Fees | Max drawdown |
|---|---|---|---|---|
| **Washout Rider (this package)** | **+$26.071430** | 2 | $0.730577 | **0.761%** |
| Washout Rider, cost sensitivity (fees ×2) | +$25.331306 | 2 | — | — |
| buy-and-hold baseline (= persistence) | −$2.768185 | 1 | $0.799053 | 2.779% |
| hold-cash baseline | $0.000000 | 0 | $0 | 0% |
| ema-cross baseline (kit) | −$86.301240 | 58 | $22.033955 | 9.088% |
| momentum baseline (kit) | −$3.262095 | 1 | $0.798855 | 2.779% |
| rsi-bollinger baseline (kit) | −$48.075042 | 19 | $7.835617 | 4.808% |
| adx-momentum baseline (kit) | −$22.288772 | 26 | $10.261654 | 2.530% |

- Official dev gate (net PnL > $0): **PASS** (+$26.07).
- Beats persistence (buy-and-hold): **YES** (+$26.07 vs −$2.77).
- Determinism: grade-local ran the bot twice; **L1 regrade reproduced byte
  for byte** (action logs identical).
- Pinned-runtime validation (round 5): the server runs entries in a pinned
  image (node22 = Node 22.23.4, per the grader's own note). Grade-local was
  re-run with Node 22.23.4 first on PATH: identical net PnL (+$26.071430),
  identical action_log_sha256 (e8731a6e…), L1 regrade byte for byte. All 20
  protocol tests also pass under Node 22.23.4 (and under Node v24).
- Guardrails: **met** (trades ok, symbols ok, drawdown ok). 0 rejected orders.
- Win rate 1.000 (1 winning round trip of 1); exposure 0.3004; sharpe 0.0394
  (grader's per-bar-marks Sharpe; cash periods included as zero-return bars —
  see the note on statistics below).

## Round trip (continuous dev run)

| Decided (bar) | Filled (bar) | Side | Price | Decision close |
|---|---|---|---|---|
| 792 | 793 | buy $900.00 notional | $58,740.78 | $58,597.60 |
| 1272 | 1273 | sell whole position | $60,490.80 | $60,561.98 |

- Entry: washout (close 100+ bps under 90-bar high) + first breakout 10 bps
  over 16-bar high + EMA-6 rising.
- Exit: 480-bar time exit (trail level $59,520 never reached first; hard stop
  never touched).
- Execution drag, reconciled separately from the fee line: the buy filled
  24.4 bps above its decision close and the sell 11.8 bps below its decision
  close — each figure is the 1-bar open gap plus the modelled 2 bps slippage
  plus constant-product impact (a $900 buy moves its own price ~13 bps).
  The grader's fee line is $0.730577 (4 bps per fill); slippage and impact
  live in the fill prices, not in that line.

## Robustness gate — honest verdict: NOT fully passed

| Criterion | Result |
|---|---|
| Net PnL > 0 | ✅ +$26.07 |
| Beats persistence baseline | ✅ +$26.07 vs −$2.77 |
| Positive in both window halves | ❌ Half 1 = $0.00 (no trade in half 1 — flat, not a loss); half 2 = +$26.07 |
| ≥4 of 6 four-hour blocks non-negative | ✅ 6 of 6 (+0.00 / +0.00 / +0.00 / +10.22 / +6.70 / +9.15, mark-to-market — see note) |
| ≥2 winning trades from different blocks | ❌ 1 winning trade (block 3). A second leg was searched for (post-exit dip re-entry, several parameter sets) — none fired before the 1338 entry cutoff |
| Max drawdown ≤ 25% (race bar) | ✅ 0.76% full run |
| ≥1 trade (race bar) | ✅ 2 fills = 1 round trip |
| Fees ×2 still profitable | ✅ +$25.33 (grader) |
| Slippage ×2 / depth halved / all combined | ✅ +$25.70 / +$23.79 / +$22.69 (simulator, exact fill math) |

Notes on the two failures, stated plainly:

- The block figures are mark-to-market slices of ONE position, not six
  independent environments: three blocks are cash ($0) and the other three
  are pieces of the same round trip. Likewise the half-2 figure is not
  evidence that a separately initialised half-2 run would reproduce the trade.
- "Structural to the window" is claimed only within the searched families:
  a full-grid scan (1,296 primary + 2,916 fallback configurations,
  exact-fill simulator) found ZERO configurations passing the full gate.
  That does not prove no other strategy could pass, or that half 1 held no
  tradable edge — only that none of the tested families found one, and every
  family tested either stays flat or loses in half 1. Forcing a half-1 trade
  would lower total PnL. This is disclosed, not hidden.

## No-trade policy (live window)

If no washout-recovery prints on the live window, the bot takes a
minimum-size ($1) eligibility position at bar 1400 so the entry meets
the race's minimum-trade bar (≥1 trade). It buys eligibility, not
profit: $1 of exposure under the normal exits, expected trading PnL
~$0.00 — measured −$0.01 on the dev window (the three eligibility-only
neighbour corners each lose a cent). Attempts end at bar 1436, so even
the latest fill (1437) still leaves two sell opportunities; a rejected
$1 buy is retried on the next bar (tested K3). The trade fires only
when no buy has ever filled — including a position reconciled from the
account without a usable fill record (tested M2) — and never after a
halt (tested K2). In a live window where fewer than 50 entries beat
~$0.00 it could place; that probability cannot be measured from one dev
day and is not claimed here. If even the eligibility trade cannot fill,
the entry finishes flat and fails the race bar — disclosed, not
justified away. No larger "insurance" trade is added: no tested one is
positive-expectation (every trend variant measured on the dev window
scores ~$0 or worse).

## Parameter plateau (anti-overfit test, exact simulator)

Shipped centre: washout D=90 / d=100 bps, valid W=180 bars, breakout
K=16 / b=10 bps, EMA F=6 rising 5 bps over Q=3 bars, exits H=260 / A=180 /
T=220 / L=50 / M=480 bars, size 90% of marked equity.

Neighbour profile (one grid step each way, 25 neighbours, measured at the
shipped 90% size in the exact-fill simulator — the centre was re-graded at
90%: +$26.07, same fills). The simulator models the $1 eligibility trade,
so the three former zero-trade corners now show the eligibility round
trip instead of exactly $0.00:

| Neighbour | PnL @90% | Verdict |
|---|---|---|
| D=60 / D=120 / D=150 | +$26.07 | ok |
| d=150 | +$26.07 | ok |
| d=200 | −$0.01 (eligibility only) | below floor — no main trade |
| W=60 | −$0.01 (eligibility only) | below floor — no main trade |
| W=120 / W=240 | +$26.07 | ok |
| K=8 / K=24 / K=32 | +$26.07 | ok |
| b=0 | +$14.13 | below floor, positive |
| b=20 | +$26.07 | ok |
| F=4 / F=10 / F=14 | +$26.07 | ok |
| Q=2 / Q=6 / Q=9 | +$26.07 | ok |
| s=0 | +$26.07 | ok |
| s=15 | +$25.29 | ok |
| s=25 | −$0.01 (eligibility only) | below floor — no main trade |
| M=360 | +$18.86 | below floor, positive |
| M=600 | +$16.16 | below floor, positive |
| M=720 | +$6.75 | below floor, positive |

Centre +$26.07 @90% (floor = centre − max($5, 20%) = $20.86). 18 of 25
neighbours ok, 7 below the strict floor — 4 positive (+$6.75 to +$18.86)
and 3 eligibility-only corners at −$0.01 (no main trade fires; the $1
eligibility round trip loses a cent on this window). The fragile axis is
the time exit (M=360/600/720 all positive, none a cliff to zero) and the
eligibility-only corners, where a one-step move deletes the main trade
entirely: on the live window the bot can end with only the $1 trade if
the washout/breakout alignment shifts.

The M=720 row is verified execution-equivalent with the shipped bot
(trace from `work/experiments.py`): the trailing stop — not the
window-aware cap — exits it. Decision bar 1424, close $59,376.01 ≤ trail
level $59,520.14 (max(entry $58,740.78 × 1.005, peak $60,859.05 × 0.978)),
filled at the 1425 open $59,228.61; the cap (sell decided by 1437) never
binds for this row.

Joint perturbations (two parameters moved at once, 8 combos): 4 of 8
identical to the centre (+$26.07: K=8+Q=6, K=32+Q=2, D=120+W=120,
d=150+K=24); b=0+F=10 → +$14.13; M=600+K=8 → +$16.16; s=15+M=360 →
+$17.69; M=360+b=0 → +$11.42 (worst joint case, still positive). No
joint perturbation turns the trade negative or zero. (The count was
"6 of 8" in an early draft, then 5 of 8; the round-9 production
verification below corrected it to four — the listed combinations are
the evidence.)

Why this centre and not the no-buffer one: the b=0 variant was
originally reported at +$29.38 from the development replica, which did
not model the bot's 3-bar EMA grace — production enters EARLIER via
the grace on this variant, into a worse fill. Production-verified
(round 9, `work/verify_configs.py`: the shipped main.ts with patched
constants through the kit's own grade-local, all 39 comparison rows
matching the corrected replica on the full printed execution record),
b=0 scores +$14.13 at 90% and +$15.40 at full size — the
shipped centre beats it on dev too, and its result still moves under
small changes (K=8 → +$13.56, Q=6 → +$15.56, s=15 → +$25.29). The
+$32.21 "sharper variant" figure quoted in earlier drafts (and in
main.ts's header before round 9) came from the same pre-grace replica
at full size and is not reproducible; it is withdrawn. The +10 bps
buffer costs nothing on this window and buys the stable entry; that,
not a dev-PnL sacrifice, is the reason for the centre.

Entry stability, verified by exhaustive enumeration (not sampling):
every integer K in 8–32 × every integer Q in 2–9 × every integer F in
4–14 — 2,200 combinations — reproduces the same entry bar (793) and the
same PnL (+$26.07). Run by `work/experiments.py`.

## Frozen-bot segment evaluation and entry-shift (round 5)

Run by `work/segments.py` in the exact-fill simulator (the strategy
replica that reproduces grade-local to the cent on the full window —
control row below). The shipped strategy, unmodified, is initialised
fresh ($1,000 cash, no carried state, race clock restarting at 0) on
truncated / offset slices of the dev day. Parameters were selected on
the full window, so this is NOT independent out-of-sample evidence; it
measures whether the frozen artefact's decisions are stable across tape
segments, and whether its flat segments are discipline rather than
accident.

| Segment (fresh start) | PnL | Trades | MaxDD | Fills (absolute bars) |
|---|---|---|---|---|
| Full window 0–1439 (control) | +$26.07 | 2 | 0.76% | buy 793, sell 1273 |
| A: first half only, 0–719 | $0.00 | 0 | 0.00% | — |
| A2: from bar 120, 120–1439 | +$26.07 | 2 | 0.76% | buy 793, sell 1273 |
| A3: from bar 240, 240–1439 | +$26.07 | 2 | 0.76% | buy 793, sell 1273 |
| B: from bar 360, 360–1439 | +$26.07 | 2 | 0.76% | buy 793, sell 1273 |
| B2: from bar 480, 480–1439 | +$26.07 | 2 | 0.76% | buy 793, sell 1273 |
| C: from bar 600, 600–1439 | +$26.07 | 2 | 0.76% | buy 793, sell 1273 |
| D: second half only, 720–1439 | $0.00 | 0 | 0.00% | — |
| E: from bar 960, 960–1439 | $0.00 | 0 | 0.00% | — |
| Block 0 standalone, 0–239 | $0.00 | 0 | 0.00% | — |
| Block 1 standalone, 240–479 | $0.00 | 0 | 0.00% | — |
| Block 2 standalone, 480–719 | $0.00 | 0 | 0.00% | — |
| Block 3 standalone, 720–959 | $0.00 | 0 | 0.00% | — |
| Block 4 standalone, 960–1199 | $0.00 | 0 | 0.00% | — |
| Block 5 standalone, 1200–1439 | $0.00 | 0 | 0.00% | — |

What this does and does not show, stated plainly:

- From every measured start at or before bar 600 (0, 120, 240, 360,
  480, 600) the frozen bot reproduces the identical trade to the cent —
  its decision path does not depend on state carried from before the
  setup, only on the setup itself. These are artefact-stability
  checks, not validation: the parameters were still selected on this
  day, and segments B/C succeeding is not evidence about any other day.
- Segment D is an honest negative: started at bar 720, the bot takes NO
  trade. The washout trough (~bar 751) arrives only ~31 bars into the
  segment, before the 90-bar lookback can register a washout, and by the
  time 90 closes exist the recovery no longer prints one. The entry is
  context-dependent: it needs to observe the decline with enough
  history. This limitation binds in ANY window, including the live one:
  the live bot also starts with no history, so a washout and recovery
  inside roughly the first 90 bars of the live window would be missed
  the same way (pinned behaviourally by protocol test R, which replays
  the scenario_entry tape without its 100 leading flat bars and buys
  nothing). It is disclosed, not fixed — the 90-bar lookback is the
  strategy, and shortening it is a different, unmeasured strategy.
- Segments A and E are flat by discipline: no washout-recovery setup
  completes inside them (A ends before the trough; E starts after the
  rally, and the post-peak decline prints no confirmed recovery), and
  the bot forces nothing — no eligibility trade either, since a
  segment shorter than 1,400 bars never reaches the eligibility bar.

Entry-shift (same simulator; a forced 90%-size entry decided at the
bar shown, filled one bar later, exited by the shipped exit rules —
this isolates how much of the result is the episode versus the exact
entry bar):

| Entry decided (bar) | PnL | MaxDD |
|---|---|---|
| 753 | +$26.90 | 0.76% |
| 773 | +$31.84 | 0.76% |
| 783 | +$30.65 | 0.76% |
| 788 | +$29.38 | 0.76% |
| 793 (shipped decision: 792) | +$25.29 | 0.76% |
| 798 | +$26.36 | 0.76% |
| 803 | +$26.51 | 0.76% |
| 813 | +$23.98 | 0.76% |
| 833 | +$18.19 | 0.83% |

Every forced entry across an 80-bar span around the shipped one stays
strongly positive (+$18.19 to +$31.84): the episode's edge is broad,
not a knife-edge on bar 793 — and the shipped confirmation bar is not
even the best of them (773 scores higher), which is what "not tuned to
the exact bar" looks like. This is still the same single episode; it
bounds the timing sensitivity of the result, nothing more.

Exhaustive version (round 6, same simulator): EVERY forced entry bar
from 753 to 833 — 81 of 81 positive, minimum +$16.05 (bar 830),
maximum +$34.97 (bar 760), worst maxDD 0.96%. Run by
`work/segments.py`.

## Size calibration and the joint timing × cost case (round 6)

Run by `work/sizing.py` in the exact-fill simulator. The 90% size was
a round-number haircut through round 5; this is its measured basis.
Dev PnL and drawdown both scale almost linearly with size — there is
no interior optimum on this episode, and none is claimed:

| Size | Centre PnL | MaxDD | Centre, combined cost stress | Forced-entry range (9 bars) |
|---|---|---|---|---|
| 50% | +$15.05 | 0.43% | +$13.73 | +$10.64 … +$18.28 |
| 60% | +$17.89 | 0.51% | +$16.13 | +$12.61 … +$21.76 |
| 70% | +$20.67 | 0.59% | +$18.43 | +$14.53 … +$25.18 |
| 80% | +$23.40 | 0.68% | +$20.61 | +$16.39 … +$28.54 |
| **90% (shipped)** | **+$26.07** | **0.76%** | **+$22.69** | **+$18.19 … +$31.84** |
| 100% | +$28.69 | 0.84% | +$24.65 | +$19.95 … +$35.09 |

The fraction is therefore set by a stated tail budget, the only basis
the measurements support — in two parts, after the round-6 judge
correctly objected that the first version of this paragraph presented
an unexercised scenario sum as a measured calibration:

1. **Execution tail** (modelled): once an exit is decided near the
   stop, the loss is the 260 bps stop, plus the observed ~36 bps of
   decision-to-fill drag, plus a gap through the full 300 bps
   sell-slippage limit ≈ 5.96% of the position ≈ 5.4% of equity at
   90% sizing (5.96% at full size).
2. **Market gap tail** (exercised on the actual bot, protocol test
   T): a close that gaps straight through the stop decides the exit
   on that same bar, but the loss is ≈ size × the gap, which no exit
   logic can bound. Measured realized losses at the shipped 90% size:
   a −7.0% gap close loses **6.36%** of equity (T1); a −10.0% gap
   close loses **9.06%** (T2); three successive gapped rejections of
   the stop exit followed by an inside-limit fill lose **4.06%**
   (T3 — the rejections cost less than the single big gap because the
   closes recovered); an adverse terminal path held to the 1437
   window-aware exit loses **0.99%** (T4).

The 90% point keeps part (1) inside ~1.35× the 4% halt threshold and
trims every part-(2) outcome by a tenth versus full size, while
giving up $2.62 (9.1%) of dev PnL. A different risk budget would pick
a different point on the same table — the table and the exercised
losses, not the point, are the evidence.

Correction (round 8): the 100% row above was regenerated. The
research replica previously capped every buy at cash / 1.005, so its
"100%" row was really 99.5025% (+$28.56); the shipped bot caps only
at cash, and the replica now matches it (+$28.69 at a true 100%). The
replica also now seeds peak_close with the decision close at both buy
sites, as main.ts does. Neither change moves the shipped centre
(+$26.07), the neighbour counts (18/0/7), the joint count (5/8), or
any forced-entry number — all regenerated and identical in round 8.
(The joint count and the b=0 / s=15 rows were themselves corrected in
round 9 by the production verification — see the plateau section.)

Joint timing × cost case (the combination the round-5 judge asked
for): the nine forced entries at the shipped 90% size under the
combined cost stress (fees ×2, slippage ×2, depth halved) all stay
positive — +$14.93 (bar 833) to +$28.35 (bar 773), worst maxDD 0.97%.
Timing error and cost stress together do not flip any sampled entry
negative. Same single episode; it bounds the joint sensitivity,
nothing more.

## Why the sibling 4h bot was not shipped here

DipRider (swing-dip buyer, +$11.02 on its own 4h window) ported to this
window: **−$4.26** (7 trades). Its best grid point here is +$10.08
(lookback 20, entry 60, take 120, stop 150). The 4h rule's fixed 55 bps
take-profit scalps the bounce; this window pays only for riding the
multi-hour rally. The fallback family (trend-confirmed range breakout)
peaks at +$18.71 — also below the shipped primary. Both are
development-time grid measurements, not regenerated by
`work/experiments.py` (which regenerates the centre, neighbours, joint
perturbations, cost stresses, b=0 fragility, the M=720 trace, and the
exhaustive K/Q/F sweep — not the full 1,296/2,916 development grids).

## Context

- Perfect-foresight DP bound for this window (13 bps/side, all-in):
  ≈ +$71.76; best single round trip +$41.44 (buy bar 751, sell bar 1240).
  This package captures ~36% of the DP bound. The bound uses future
  information and estimates no live ranking probability. Regenerated in
  round 5 by `work/segments.py` (closes only, all-in/all-out, unlimited
  round trips, 13 bps charged multiplicatively per side, position valued
  flat at the end): DP bound +$71.63, best single round trip +$41.51 —
  corroborating the development-time figures within method noise (the
  original's exact price basis differed slightly).
- Public dev board top scores at build time: ~+$32.5 / +$32.4 / +$28.5 /
  +$24.2 / +$23.4 (same exposed day — not a live-ranking estimate).
  This package's +$26.07 sits in that league.
- Live-window risk (stated in the design): a relief rally after a washout
  can fail and roll into another leg down; a short breakout with a rising
  fast EMA can occur inside a larger decline. Mitigations in the design:
  the entry waits for a confirmed breakout + rising EMA (no falling-knife
  buys), the 260 bps hard stop and the latching 4% equity halt trigger
  liquidation, and the 480-bar hold plus trailing stop exit a stalled rally.
  Neither the stop nor the halt is a loss cap: a next-open gap, a rejected
  sell, or a missing execution bar can carry the loss beyond either level —
  and potentially beyond the race drawdown limit. The 4% halt is a tail
  guard, not a routine trigger (observed maxDD 0.76%); it can lock the bot
  out for the rest of a recovery-rich day after early losses — that
  trade-off is accepted.
- Giveback profile: before the trailing stop arms (180 bps), a trade can
  give back almost all of its open profit toward the 260 bps hard stop.
  The trailing floor (+50 bps) is a minimum for the trailing-stop trigger
  level: once armed, the stop is guaranteed to engage by the time the
  close falls to entry + 50 bps (it may engage earlier if the peak-based
  level is higher). It bounds neither the decision close from below — a
  gap-down close can be lower — nor the fill price, which lands one open
  later.
- Missing bars: lookbacks count received CBBTC closes, but washout age,
  hold length, retry lifetime and cooldown count the race clock (batch
  seq), not observations — so a missing close cannot stretch the hold past
  the window end (tested E2). The race tolerates ≤2% missing bars, so the
  lookback drift is bounded (~29 bars); a latched exit is still re-sent
  on a bar-less batch (tested below).
- Warm-up: this competition ships no warm-up bars (no `warmup_bars` in the
  kit's harness config), so `warmingUp` is always false here; the guard is
  kept in code anyway. Verified against the kit, not assumed.
- Terminal behaviour: an order decided on the last batch is rejected
  (`after_end`, RULES.txt) and any position still held is sold at the last
  close (RULES.txt). The bot does not rely on that alone: its time exit is
  window-aware, so the latest entry (bar 1338) still gets the bot's own
  exit, decided at bar 1437 at the latest, leaving one retry slot (a sell
  decided at 1438 fills at the final bar's open; tested I). Only a double
  rejection falls back to terminal flattening, and no order is decided on
  the last batch (1439; tested J). The shortened hold for late entries is
  validated as timing only (protocol tests E/E2); its P&L is not measured
  on the dev window because the dev entry is at bar 792 and the
  window-aware branch never binds there.

## Judge critique round 1 (Mode MAX strict judge) — 43/100, DO NOT SHIP

Panel: SolAPI gpt-6.1-sol Mode MAX (responses-max), reviewing main.ts and
this evidence file. Score **43/100** (Protocol 21/30, Live strategy 11/40,
Robustness 8/20, Packaging 3/10). Central blocker, stated by the judge and
accepted: almost the whole account is committed on one retrospectively
selected winning episode — no parameter fix can manufacture independent
live-window evidence from one dev day. The fixable findings and what was
done (all fixes are the builder's own edits; no judge output was pasted
into shipped files):

1. **(High) Rejected stop sells were not latched** — a rejected sell was
   retried only while its trigger still held. FIXED: `exitPending` latches
   on any exit condition and the sell is re-sent until the account shows
   the position gone, even if the price recovers. Tested (protocol test A).
2. **(High) Entry cutoff + 480-bar hold could schedule an exit past the
   window end.** FIXED: the hold is window-aware —
   `min(480, 1437 − entrySeq)` — so the latest entry (1338) exits by
   bar 1437, leaving one retry slot (a sell decided at 1438 still fills
   at the final bar's open; tested I/J). Dev result unchanged (entry 792 →
   min(480, 645) = 480).
3. **(Medium) A rejected buy discarded the only opportunity; EMA
   confirming one bar after the breakout also discarded it.** FIXED: a
   rejected buy retries while the recovery holds (`buyAttempted`), and the
   entry tolerates EMA confirmation up to 3 bars after the first breakout
   bar. Tested (protocol test B). Dev result unchanged (buy filled first
   try on dev).
4. **(Medium) No washout consumption / cooldown.** FIXED: a washout is
   consumed when its entry FILLS (not when decided, so a rejected buy can
   still retry); a later entry needs a fresh washout. Dev result unchanged.
5. **(High) 100 bps sell limit could block emergency liquidation.**
   FIXED: sells now carry max_slippage_bps = 300 (buys stay 100). Normal
   fills sit ~0.1–0.3% from the close, so the wider sell limit only binds
   in a crash gap. Dev result unchanged.
6. **(High) ~99.5% sizing on an unvalidated signal.** FIXED: size is now
   90% of marked equity (the Mode MAX design's own sizing rule). Dev PnL
   +$28.56 → +$26.07 (re-graded; the smaller size also pays slightly less
   impact).
7. **(Low) Fill/price validation gaps.** FIXED: fills are accepted only
   for this symbol, filled status, finite price > 0; closes are accepted
   only if finite and > 0; the entry fill falls back to the decision close
   if no fill price ever arrives; fill reconciliation and the halt check
   run before the missing-bar early return, so a latched exit is re-sent
   on a bar-less batch. Tested (protocol test D).
8. **(Low) Comment overstatements.** FIXED: trailing-floor wording now
   says it bounds the decision close, not the fill; the 1.005 divisor is
   gone with the 90% sizing; peakClose is documented as the highest close
   since entry.
9. **(Low) Fee/execution-drag conflation.** FIXED: see the reconciliation
   above (fee line $0.73 vs fill-vs-decision-close drag).
10. **(Medium) Neighbourhood claim under-specified.** FIXED: the full
    neighbour table is now in this file (above).
11. **(High/Medium) Selection bias, n=1, half-1, trending-down live
    window, halt lock-out, time-exit sensitivity.** NOT fixable by code
    changes; disclosed as the structural ceiling in the sections above
    (no-trade policy, robustness gate, live-window risk). No second
    winning trade and no positive half-1 trade exist in the searched
    families.

## Judge critique round 2 (Mode MAX strict judge) — 53/100, DO NOT SHIP

Panel: SolAPI gpt-6.1-sol Mode MAX (responses-max), reviewing main.ts and
this evidence file after the round-1 fixes. Score **53/100** (Protocol
25/30, Live strategy 12/40, Robustness 9/20, Packaging 7/10). The
structural ceiling is unchanged: one selected winning episode cannot
establish a top-tier live entry. The fixable findings and what was done
(all fixes are the builder's own edits; no judge output was pasted into
shipped files):

1. **(#2, High) Window-aware hold still fails with missing bars** —
   `heldBars` counted observations, not the race clock, so a missed close
   could push a late exit onto the final batch (`after_end`). FIXED: the
   bot now keeps two clocks — `seq` (race clock, from the batch) for the
   entry cutoff, washout age, hold length, retry deadline and cooldown,
   and the observation index for closes/EMA/highs. On a complete feed the
   two agree, so the dev trade is unchanged (re-graded: identical
   +$26.071430, same action_log). Tested (E2: late entry + one missing
   close mid-hold → time exit still at bar 1438).
2. **(#3, High) No-trade policy justification invalid.** FIXED: the
   policy section above now states plainly that a flat live run FAILS the
   race bar and forfeits the 50 paid places; the old "cannot reach top 50
   anyway" reasoning is withdrawn. No insurance trade is added because
   none tested is positive-expectation.
3. **(#5, Medium) Halt on a bar-less batch did not initiate
   liquidation.** FIXED: the halt and time-exit checks now run on every
   held batch, including bar-less ones, before the missing-bar early
   return. Tested (G). Note: in the real harness equity is marked at the
   latest close, so a halt can only newly trigger on a batch that moves
   the account — this is defence-in-depth, verified with an injected
   account-side equity drop.
4. **(#6, Medium) Washout consumption incomplete when the fill record is
   absent + no cooldown.** FIXED: the washout is now also consumed in the
   held branch (covers a position shown by the account without a usable
   fill record), and a 60-bar cooldown (`lastExitSeq`) blocks re-entry
   after any exit. Dev result unchanged (single trade).
5. **(#7, Medium) Retry lifetime unbounded + grace semantics.** FIXED:
   retries are bounded by `RETRY_BARS = 10` from the buy attempt, and the
   grace window is documented with the judge's deterministic test:
   closes 90×102, 60×100, then 100.11 and 100.12 (EMA rise 3.14→5.67
   bps, second close fails the updated breakout threshold 100.21011) →
   NO buy; final close 100.23 (EMA rise ~8.82 bps) → buy at bar 151.
   Tested (F, both variants, exact numbers).
6. **(#8, Medium) Neighbourhood narrow, no joint perturbations,
   late-entry shortened hold unvalidated.** FIXED: joint perturbations
   (8 two-parameter combos) added above; late-entry hold validated as
   timing only (tests E/E2) with the P&L limitation stated explicitly.
7. **(#9, Medium) Block figures stale (summed to +$28.50 at 100% size)
   and the neighbour table measured at 100% size.** FIXED: all figures
   regenerated at the shipped 90% size from the rebuilt exact-fill
   simulator (blocks +0.00/+0.00/+0.00/+10.22/+6.70/+9.15 = +$26.07,
   reconciling to the grade-local headline; neighbour table at 90%).
8. **(#10, Medium) Trailing-floor wording still wrong.** FIXED: the
   floor is now described correctly as a minimum trigger level (see the
   giveback note above), not a bound on the decision close.
9. **(#11, Medium) Cost robustness untested beyond fees ×2.** FIXED:
   slippage ×2 (+$25.70), depth halved (+$23.79), all combined
   (+$22.69) — all still strongly positive (simulator, exact fill math;
   fees ×2 cross-checked against the grader: +$25.33 both).
10. **(#12, Low) Comments overstate ("only real edge", peakClose
    seeding).** FIXED: header thesis softened to "strongest edge found
    in the searched families"; entry stability described as a hypothesis;
    `peakClose` is seeded with the entry decision close at buy time.
11. **(#13, Low) Reproducibility — attach the test driver / simulator /
    raw outputs.** FIXED: the protocol driver ships in this package as
    `tests/test_protocol.py` (path-relative, no hardcoded paths) and the
    research simulator as `work/sim24.py` + `work/search2.py` in the
    builder workspace; raw grade-local output is quoted in the checklist.

## Judge critique round 3 (Mode MAX strict judge) — 53/100, DO NOT SHIP

Panel: SolAPI gpt-6.1-sol Mode MAX (responses-max), reviewing main.ts,
this evidence file, the protocol driver, the research simulator, and the
raw grade-local output after the round-2 fixes. Score **53/100**
(Protocol 26/30, Live strategy 12/40, Robustness 10/20, Packaging 5/10).
Same total as round 2; the judge states the structural ceiling explicitly:
with this day as the sole performance sample, live-window strategy
quality is capped at 12/40, and correcting every fixable defect could
bring the total only into roughly the low 60s — a materially higher
score requires evidence from a strategy frozen before evaluation on
unused windows. That evidence does not exist for this bounty (the dev
window is the only data; the live window is in the future), so the
ceiling stands. The fixable findings and what was done (all fixes are
the builder's own edits; no judge output was pasted into shipped files):

1. **(Critical) Grade-local reports `eligible: ranked yes, prize no`
   (`no_transcripts`, `coverage_below_gate`, `cost_unpriced`), with
   `authored 0.000000000 of 837 counted lines`.** PARTLY a
   misreading, and the correction matters: the kit's own output says
   "the site's transcript gate runs at submission" — grade-local is run
   without a bundle, so no transcripts, no coverage and no priced cost
   exist yet at that stage. `prize no` at grade-local time is the normal
   pre-submission state, not a code defect; the gate is run at submit
   time (`makefun check --kit . --repo <repo>`) over the bundled
   transcripts. What the finding DOES establish is that the package as
   supplied — unbundled, unarchived — is not submittable yet: the
   builder-session archive (the prerequisite for the transcript bundle)
   is part of this delivery, and the submit-time check is the main
   agent's step, not the bot's. Recorded here so the "prize no" line is
   not mistaken for a trading failure.
2. **(High) Live-edge evidence remains one selected episode after a
   substantial search.** NOT fixable by code changes; the ceiling
   (see above). No second window exists to evaluate on.
3. **(High) The live policy can knowingly fail the minimum-trade
   requirement; a small negative trading expectation does not by itself
   establish negative expected PRIZE value, since trading changes
   eligibility.** FIXED as far as it can be measured: the bot now takes
   a minimum-size ($1) eligibility position at bar 1400 when no buy has
   ever filled (see the no-trade policy section). The probability that
   the live 50th place sits at or below ~$0.00 cannot be measured from
   one dev day and is not claimed. Dev result unchanged (a trade already
   filled on dev, so the eligibility branch never fires there).
4. **(High) The research implementation does not faithfully represent
   the shipped bot (no grace/retry/cooldown/consumption/latch in the
   simulator; sells at 100 bps limit vs 300 in main.ts; M=720 row
   claimed not execution-equivalent).** FIXED in part, and one
   sub-claim corrected: the simulator now applies the window-aware hold
   (`min(M, 1437 − entrySeq)`) and the 300 bps sell limit, and the
   experiments are regenerable from a single entry point
   (`work/experiments.py`). The grace/retry/cooldown/consumption/latch
   remain omitted from the simulator — but they are dev-neutral by
   construction (none activates on the dev window: no rejection, no late
   EMA, one entry), proven by the centre matching grade-local to the
   cent, so the neighbour/joint/stress numbers stand. On the M=720 row
   the judge was wrong: both the simulator and the shipped bot exit via
   the trailing stop (decision bar 1424, filled at the 1425 open) —
   the window-aware cap at 1437 never binds for that row — verified by
   re-running the simulator after the alignment.
5. **(Medium) The ten-bar retry deadline still rolls forward** — every
   emitted buy re-stamped `buyAttemptSeq`, so consecutive rejections
   kept `seq − buyAttemptSeq` at one. FIXED: the episode is stamped once,
   at the first buy or at a fresh first breakout; a retry never moves
   the deadline. Tested (H: retries at 152..161, none at 162+).
   Dev result unchanged (no rejection on dev).
6. **(Medium) The terminal claim guarantees a timely sell DECISION,
   not completed liquidation** — a sell decided at 1438 can be rejected,
   and a sell retried on 1439 is itself `after_end`. FIXED: the exit is
   now decided by bar 1437 at the latest (one retry slot), no order is
   decided on the last batch, and the "does not rely on flattening"
   claim is qualified (only a double rejection falls back to terminal
   flattening). Tested (I: rejected 1437 sell retried at 1438, filled at
   the final open; J: double rejection → no order on the last batch).
   Dev result unchanged.
7. **(Medium) The protocol test runner returns success after assertion
   failures.** FIXED: failures are accumulated and the runner exits
   nonzero when any occur; teardown asserts the bot terminates with
   code 0.
8. **(Medium) Important rejection and risk paths remain unverified
   (retry expiry, cooldown boundaries, fill-less reconciliation,
   terminal liquidation, gap/depth scenarios); the stop and halt are
   liquidation triggers, not loss caps.** FIXED in part: retry expiry
   (H), terminal liquidation (I/J), cooldown boundaries (L), and
   fill-less reconciliation (M) are now tested; the "cap the damage"
   wording is corrected to "trigger liquidation" with the gap caveat.
   Execution-aware gap/depth scenarios for the stop/halt remain
   untested — the driver uses simple fills — and are disclosed as a
   limitation, not claimed.
9. **(Medium) Research reproducibility and target-runtime validation
   incomplete (hardcoded paths, no experiment entry point, no pinned
   container validation).** FIXED in part: kit path is now
   parameterised (`KIT_DIR` env), the import path is relative to the
   file, and `work/experiments.py` regenerates every simulator number
   in this file. Pinned-runtime (node22) container validation was not
   run in this environment; the kit's own grade-local note (result_sha
   differs by node version, the score does not) is the basis, and the
   bot is plain TS on the kit SDK with no node-version-specific APIs.
10. **(Low) The joint-perturbation summary is internally
    inconsistent** ("six of eight" but five listed). FIXED: the count
    is five of eight; the earlier draft miscounted.

## Judge critique round 4 (Mode MAX strict judge) — 57/100, DO NOT SHIP

Panel: SolAPI gpt-6.1-sol Mode MAX (responses-max), reviewing main.ts,
this evidence file, the protocol driver, the research simulator, the
experiment runner, and the raw grade-local + protocol-test outputs after
the round-3 fixes. Score **57/100** (Protocol 27/30, Live strategy
12/40, Robustness 12/20, Packaging 6/10) — up from 53, in line with the
round-3 prediction of "roughly the low 60s" if every fixable defect were
corrected. Live strategy stays capped at 12/40: the evidence is still
one retrospectively selected winning episode, and no fix can manufacture
independent live-window evidence from one dev day. The round-3 findings
were judged as follows, and the new findings were fixed (all fixes are
the builder's own edits; no judge output was pasted into shipped files):

Round-3 findings, re-judged: #1 prize eligibility **partly closed** —
the grade-local `prize no` does not establish final disqualification
(the gate runs at submission), but no archive or successful gate check
appeared in the supplied material (the archive is part of THIS delivery
— see the checklist — and the submit-time check is the main agent's
step); #2 one episode **still open** (structural); #3 zero-trade policy
**closed as a policy defect** (eligibility branch added); #4 research
model **partly closed** (hold + sell limit aligned; grace/retry/
cooldown/latch/eligibility still omitted from the simulator — but the
eligibility omission is now fixed, see below — and the judge withdrew
the old M=720 cap objection as a demonstrated mismatch); #5 retry
deadline **closed for the reported defect**; #6 terminal **partly
closed** (ordinary entries fixed; eligibility late fills excepted —
fixed below); #7 test runner **closed**; #8 coverage **partly closed**
(exact 59/60 cooldown boundary untested — the condition is a single
integer comparison, covered inside at ~+35 and well beyond at ~+190 —
and execution-aware gap/depth scenarios for the stop/halt remain
untested, disclosed as a limitation); #9 reproducibility **partly
closed** (KIT_DIR + file-relative imports + experiments.py; the
experiments runner did not regenerate every claimed number — narrowed
below); #10 joint count **closed**.

New round-4 findings and fixes:

1. **(Medium) Late eligibility fills bypass the claimed terminal
   protection** — buys decided at 1437/1438 could fill at the final
   bar's open with no bot-generated sell. FIXED: eligibility attempts
   now end at bar 1436, so even the latest fill (1437) leaves two sell
   opportunities (decided 1437, retried 1438). Tested (K3: retries
   1400..1436, none at 1437+). Dev result unchanged.
2. **(Medium) Account-only reconciliation did not update
   `everFilled`** — a fill-less position could be traded and exited
   while the flag stayed false, allowing a later eligibility trade.
   FIXED: the held branch now sets `everFilled = true` whenever the
   account shows a position. Tested (M2: no eligibility trade after a
   fill-less trade). Dev result unchanged.
3. **(Medium) A fresh breakout with delayed EMA confirmation could
   inherit an expired retry anchor** — the old `buyAttemptSeq` survived
   when a grace buy followed a fresh first breakout. FIXED: a fresh
   first breakout now resets the retry-episode state when observed, so
   the grace buy gets the new episode's window. Tested (H2: grace buy
   184, retries to 194). Dev result unchanged.
4. **(Medium) The "zero-trade corners" no longer demonstrated outcomes
   of the shipped policy** — the simulator omitted eligibility, so the
   corners showed $0.00 while the shipped bot takes the $1 trade. FIXED:
   the simulator now models eligibility exactly as in main.ts (same
   1400–1436 window, same $1 size, same exits); the three corners now
   measure −$0.01 each. The blanket "dev-neutral" claim is narrowed
   accordingly (see the plateau section).
5. **(Low) The reproduction promise exceeds the experiment runner** —
   the full development grids, DP bound, sibling/fallback results, b=0
   variants, and the exhaustive K/Q/F ranges were not all regenerated.
   FIXED in part: `work/experiments.py` now also regenerates the b=0
   fragility variants, the M=720 fill trace (decision bar 1424, close
   $59,376.01 ≤ trail level $59,520.14, exit_reason=trail), and the
   exhaustive K/Q/F sweep (2,200/2,200 identical). The full 1,296/2,916
   development grids, the DP bound, and the sibling/fallback peaks
   remain development-time measurements and are now labelled as such in
   this file rather than implied to be regenerated.

## Judge critique round 5 (Mode MAX strict judge) — 62/100 canonical, DO NOT SHIP

The round-5 prompt was sampled three times and returned 66, 62 and 59
(Protocol 28 in all three; Live 12–16, Robustness 12–14, Packaging
6–8). Judge sampling variance is roughly ±4; the canonical record is
the 62 sample (28/15/13/6). Evidence added before the round: pinned
Node 22.23.4 validation (identical action log), protocol tests N
(exact cooldown boundary) and O (execution-gap sell), the frozen-bot
segment evaluation and entry-shift in this file, and a regenerated DP
bound (+$71.63; best single round trip +$41.51, `work/segments.py`).
Findings and dispositions:

1. **(High, fixable) Entry timing not consistently measured in
   race-clock bars** — `decide()` pushed every usable bar in a batch
   into the observation history while `seq` advanced once per batch, so
   a multi-bar batch would desync the observation clock from race-clock
   deadlines. FIXED (round 6): at most one observation per batch (the
   last usable close); pinned by protocol test Q. A timestamp-derived
   index was rejected on evidence (the driver sets bar t from seq, so
   timestamps would shift every deadline by one bar).
2. **(High, structural) One-episode evidence** — segments/blocks do not
   create independent validation. NOT fixable with the data that
   exists; the segment text now frames them as artefact-stability
   checks and says so.
3. **(High→Medium) No sizing calibration** — FIXED (round 6) by the
   measured size sweep and tail-budget derivation in this file
   (`work/sizing.py`).
4. **(Medium) No forced-entry × stressed-cost measurement** — FIXED
   (round 6): joint grid in this file, all nine entries ≥ +$14.93
   under the combined stress; exhaustive 81-bar entry sweep 81/81
   positive.
5. **(Medium) Test O's rejection was injected, not derived; the halt
   gap path was untested with execution-aware fills** — FIXED (round
   6): the driver now enforces each order's max_slippage_bps itself
   and test O asserts the derived rejection plus an inside-limit
   control; new test P covers the gapped liquidation end to end.
6. **(Medium) The segment text dismissed the warm-up limitation for
   live trading** — CORRECTED (round 6): the limitation binds in any
   window's first ~90 bars, including live; pinned by new test R.
7. **(Low) Conclusions exceeded the enumerated measurements** — FIXED
   (round 6): starts enumerated (0/120/240/360/480/600), blocks listed
   individually, entry claim backed by the exhaustive sweep.
8. **(Low) The protocol driver could hang awaiting a reply** — FIXED
   (round 6): 15-second reply deadline.

## Judge critique round 6 (Mode MAX strict judge) — 65/100, DO NOT SHIP

Protocol 30/30 (the panel found no remaining contract violation),
Live 12/40, Robustness 15/20, Packaging 8/10. The one-episode
deduction (−28 in Live) was stated to be the ONLY deduction for that
problem. Fixable findings and dispositions:

1. **(Robustness −2) The tail budget was an unexercised scenario
   sum** — a −10% close loses ~9% of equity before any exit is
   decided, which the "worst modelled loss ≈5.4%" wording obscured.
   FIXED (round 7): protocol test T exercises −7% and −10% stop
   overshoots, three successive gapped exit rejections, and an
   adverse terminal path on the actual bot (realized losses 6.36% /
   9.06% / 4.06% / 0.99% of equity); the sizing rationale in this file
   and in main.ts is restated in two parts (execution tail modelled,
   market gap tail exercised) with the −10% case stated plainly.
2. **(Robustness −2) The actual bot's trailing-stop trigger was
   untested** (the dev trade exits by time; the M=720 trace drives
   the Python replica). FIXED (round 7): protocol test S pins the
   arming boundary, the floor-controlled level, the peak-controlled
   level, and a rejected trailing exit, all on the real process.
3. **(Robustness −1) The reply deadline still permitted a hang on a
   partial line** (select() + blocking readline()). FIXED (round 7):
   byte accumulation under one absolute deadline; regression test U
   (partial-line stub rejected in 2.0 s under a 2 s deadline).
4. **(Packaging −2) Research packet incomplete; stale reproduction
   expectation** — sim24.py/search2.py were not in the review packet,
   and experiments.py's header still advertised the pre-round-4
   neighbour counts. FIXED (round 7): both files are supplied to the
   panel from round 7 on, and the experiments.py header now states
   the current counts (18 ok / 0 zero-trade / 7 below-floor).

## Judge critique round 7 (Mode MAX strict judge) — 70/100, DO NOT SHIP

Protocol 30/30, Live 12/40, Robustness 18/20, Packaging 10/10. All
round-6 fixable findings were closed by the panel. One fixable
finding remained:

1. **(Robustness −2) Research-model fidelity** — the replica's buy
   capped notional at cash / 1.005, so the sweep's "100%" row was
   really 99.5025% and the claimed $2.49 full-size cost was
   unsubstantiated; the replica also did not seed peak_close at buy
   decision as main.ts does, and its header inferred all-config
   validity from the centre match despite the omitted paths. FIXED
   (round 8): the reserve is removed and peak_close is seeded at both
   buy sites, exactly as in main.ts; the header's equivalence claim
   is narrowed to the single-clean-round-trip path class every
   reported configuration demonstrably takes; all sweeps were
   regenerated — centre, neighbours, joint, segments and forced
   entries identical, the true-100% row now +$28.69 and the full-size
   cost of the shipped 90% now $2.62 (see the correction note in the
   sizing section). The panel stated that closing this finding would
   raise its assessment to 72/100, and that improving Live requires
   evaluation on unused windows with the strategy frozen beforehand —
   data that does not exist for this bounty.

## Judge critique round 8 (Mode MAX strict judge) — 71/100, DO NOT SHIP

Protocol 30/30, Live 12/40, Robustness 19/20, Packaging 10/10. The
round-7 fidelity finding was mostly closed; one combined point
remained:

1. **(Robustness −1) Forced-entry peak seed + equivalence
   verification** — the forced-entry route in segments.py still reset
   peak_close without seeding it, and two fills per configuration did
   not by themselves establish the narrowed equivalence claim (the
   simulator silently discarded slippage rejections, and production's
   grace route could accept entries the replica skipped). FIXED
   (round 9), beyond the panel's ask: sim24 now records every
   attempted order and rejection; the forced-entry route seeds
   peak_close with the decision close; and `work/verify_configs.py`
   runs the SHIPPED main.ts (constants patched, asserted) through the
   kit's own grade-local for the centre, all 25 neighbours, all 8
   joint perturbations and the sizing rows (39 comparison rows; the
   centre row covers the 90% sizing, so all six sizing settings are
   represented). The verification caught real divergences the panel
   had only hypothesised: on b=0 and s_bps=15 configurations the
   replica entered late because it did not model the 3-bar EMA grace.
   The grace is now implemented in the replica exactly as in main.ts,
   every sweep was regenerated (the b=0 and s=15 neighbour rows and
   the joint count changed — see the plateau section's corrected
   figures), and the final verification result is: **all 39
   production runs match the replica on the full execution record
   grade-local prints — PnL and fees to the printed precision, filled
   trades 2 = 2, rejected orders 0 = 0, max drawdown equal — with the
   grader's exit status asserted.** Attempted orders (trades +
   rejected) are therefore 2 on both sides of every row. The only
   replica omissions left (retry, exit latch, cooldown, consumption)
   engage solely after a rejection or a second setup, which the
   verification shows no reported configuration produces.

## Judge critique round 9 (Mode MAX strict judge) — 70/100, DO NOT SHIP

Protocol 30/30, Live 12/40, Robustness 19/20, Packaging 9/10. The
grace repair and the withdrawn b=0 claim were credited. Two fixable
findings, both about the verifier itself:

1. **(Robustness −1) The verifier's checks were narrower than the
   claim made for them** — it compared only PnL and fees, extracted
   no production attempt/rejection counts, and discarded the grader's
   return code. FIXED (round 10): the verifier now extracts the full
   production execution record (PnL, fees, filled trades, rejected
   orders, max drawdown), asserts the grader exited successfully, and
   compares every field against the replica (whose attempts and
   rejections sim24 records explicitly). Re-run: 39/39 MATCH.
2. **(Packaging −1) The verifier hardcoded the builder's workspace
   paths** for kit and package, and could silently verify a different
   checkout; sim24's KIT_DIR and the verifier's kit could also
   diverge. FIXED (round 10): both paths are derived from the
   verifier's own file location, and one shared KIT_DIR setting feeds
   the replica and the grader alike. The panel also corrected the
   bookkeeping: the verifier schedules 39 comparison rows, not 40 —
   the documents now say 39.

## Judge critique round 10 (Mode MAX strict judge) — 72/100, DO NOT SHIP

Protocol 30/30, Live 12/40, Robustness 20/20, Packaging 10/10. Both
round-9 verifier findings are closed by the panel, which states it
finds "no additional fixable defect warranting a scored deduction in
this packet" and "no basis to manufacture replacement deductions".
The only remaining deduction is the structural −28 in Live, counted
once: the performance evidence is one retrospectively selected
episode, and resolving it "requires evaluation with the strategy
frozen before observing unused performance windows" — data that does
not exist for this bounty. 72/100 is therefore the panel's stated
ceiling for this package on the evidence that can exist.

## Judge critique rounds 11–15 (Mode MAX strict judge) — 72/100 each, DO NOT SHIP

Five consecutive confirmation rounds on the unchanged packet, per
the council gate protocol (panel >97, maximum 15 rounds). Every round
returned the identical breakdown — Protocol 30/30, Live 12/40,
Robustness 20/20, Packaging 10/10 — with no new fixable deduction in
any round ("0 new fixable", "unchanged from round 10"). The panel is
converged: **72/100 is the final highest score**, and the only
deduction is the structural −28 in Live. Under the council rule, when
the >97 gate is not reached within 15 rounds the highest-scoring
version is the one submitted; that version is this package.

Full critique history: R1 43, R2 53, R3 53, R4 57, R5 62 (samples
66/62/59), R6 65, R7 70, R8 71, R9 70, R10 72, R11–R15 72 each.

## Protocol tests (synthetic harness, `tests/test_protocol.py` in this package)

The driver spawns `node main.ts`, speaks bars-replay/v1 with the kit's
hello values, and injects fills/rejections the dev window never produces.
The runner exits nonzero if any selected test fails, and asserts the bot
terminates cleanly after `done`:

| Test | Result |
|---|---|
| A. Rejected stop-sell retried after price recovers (exit latch) | ✅ PASS |
| B. Rejected buy retried while recovery holds | ✅ PASS |
| C. 4% equity halt liquidates and latches (no re-entry on a fresh setup) | ✅ PASS |
| D. Latched exit re-sent on a batch with no bar | ✅ PASS |
| E. Late entry (bar 1287) → window-aware time exit at bar 1437 | ✅ PASS |
| E2. Late entry (bar 1287) + one missing close mid-hold → time exit still at bar 1437 | ✅ PASS |
| F. EMA grace, judge's exact numbers: 100.12 → no buy; 100.23 → buy at bar 151 | ✅ PASS |
| G. Halt newly observed on a bar-less batch initiates liquidation | ✅ PASS |
| H. Retry episode deadline: retries at 152..161, none at 162+ | ✅ PASS |
| H2. Fresh breakout after retry expiry starts a new retry episode (grace buy 184, retries to 194) | ✅ PASS |
| I. Late-entry sell rejected at 1437 → retried at 1438, filled at final open | ✅ PASS |
| J. Double-rejected late sell → no order decided on the last batch | ✅ PASS |
| K. No-setup tape → $1 eligibility buy at 1400, time exit at 1437 | ✅ PASS |
| K2. No eligibility trade after a filled trade + halt | ✅ PASS |
| K3. Eligibility buy rejected every bar → retries 1400..1436, none at 1437+ | ✅ PASS |
| L. Cooldown: no buy inside 60 bars after an exit; second fresh setup buys | ✅ PASS |
| M. Fill-less position stopped out via entry-close fallback; no re-entry on consumed washout; fresh setup buys | ✅ PASS |
| M2. No eligibility trade after a fill-less (account-reconciled) trade | ✅ PASS |
| N. Exact cooldown boundary: first breakout at lastExit+59 blocked (setup missed, no later buy); same setup at lastExit+60 buys on that bar | ✅ PASS |
| O. Execution gap: stop sell's fill gaps 5% down at the open (past the 300 bps limit) and is rejected; latched sell re-sent at 300 bps on a recovered close; fills once the open is back inside the limit | ✅ PASS |
| P. Halt latch after a gapped liquidation: −5.1% gap bar decides the liquidation on the bar itself, fills at the gapped price, and the halt latch blocks every later re-entry (a plain stop exit would re-enter after cooldown — test L) | ✅ PASS |
| Q. Stuffed batch: a batch carrying two CBBTC bars (stale duplicate + real bar) is observed as ONE observation — the last bar only — and the grace tape buys on the same batch as the single-bar feed (test F) | ✅ PASS |
| R. Early-window limitation: the scenario_entry washout + recovery without its 100 leading flat bars buys nothing (a setup inside roughly the first 90 bars of any window is invisible) | ✅ PASS |
| S. Trailing-stop trigger boundaries on the actual bot: below the +180 bps arm no sell on a −3.0% drop; the +50 bps floor controlling (sell at 58850 ≤ 58893); the 220 bps peak level controlling (sell at 60600 ≤ 60636); a rejected trailing exit latched and re-sent | ✅ PASS |
| T. Tail-budget exercises on the actual bot: −7% overshoot → 6.36% realized equity loss; −10% overshoot → 9.06%; three successive gapped exit rejections then a fill → 4.06%; adverse terminal path to the 1437 exit → 0.99% | ✅ PASS |
| U. Partial-line hang regression: a child flushing a partial reply line then stalling hits the driver's absolute reply deadline (2 s in the test) | ✅ PASS |

All 26 tests pass under Node v24 and under Node 22.23.4 (the pinned
entry runtime). From round 6 the driver's fill math enforces each
order's own max_slippage_bps against its decision close, so test O's
rejection is derived by the execution model rather than injected.
From round 7 replies are read by byte accumulation under one absolute
deadline, so even a partial-line stall fails its test instead of
hanging the run (test U).

After all round-4 fixes, grade-local was run again on the final package:
**valid, net PnL +$26.071430, 2 trades, fees $0.730577, max drawdown
0.761%, cost sensitivity +$25.331306, guardrails met, 0 rejected,
twin-run byte-identical (action_log_sha256
e8731a6e018ba2d1942c4e6f39df317446db37be4f0e2d8a1221ddc5a54b7d3d —
identical to every earlier grade).** Every round-4 code change is
dev-neutral by construction (no rejection, no late EMA, one entry, a
trade already filled on dev), and the identical re-grade proves it.

## Package checks

- `main.ts` runs on the vendored kit SDK (`vendor/makefun-bars.ts`,
  sha256 9677370b0ab7e759c486a929afc95a11fb0fb32c7ec37053d3ebabd426aec5c8
  = the kit's own sdk hash); standard library only, no network, no clock,
  no randomness — two executions on the same data give the same orders
  (grade-local's twin-run check passed, byte for byte).
- Orders respect the caps by construction: one position, ≤1 order per bar,
  buy = 90% of marked equity and never below the $1 minimum notional,
  every buy carries max_slippage_bps = 100 and every sell 300.
- Exit levels are measured against the actual entry fill price (taken from
  the batch's fills, falling back to the decision close), and exit metadata
  is cleared only when the account itself shows no position.
- Zero-fail QA (clean-copy simulation, see checklist): grade-local from a
  fresh copy is identical (same action_log_sha256), zero errors, no
  hardcoded paths, no secrets.
