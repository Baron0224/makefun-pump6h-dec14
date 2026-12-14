# makefun-pump6h-dec14

[![make.fun · u-bryanphan-pump-fun-6h-paper-sprint-dec-14-0391a3c2](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-sprint-dec-14-0391a3c2.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-sprint-dec-14-0391a3c2?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-pump-fun-6h-paper-sprint-dec-14-0391a3c2)
[![rank](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-sprint-dec-14-0391a3c2/Baron0224/makefun-pump6h-dec14/rank.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-sprint-dec-14-0391a3c2/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-pump-fun-6h-paper-sprint-dec-14-0391a3c2)
[![reward](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-sprint-dec-14-0391a3c2/Baron0224/makefun-pump6h-dec14/reward.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-sprint-dec-14-0391a3c2?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-pump-fun-6h-paper-sprint-dec-14-0391a3c2)

Pump.fun 6H Paper Sprint (Dec 14) — anchor-confirm momentum bot

A deterministic paper-trading bot for make.fun's `pumpfun-replay/v2`
harness (`agent-fun/replay/v2`), built for the competition
`u-bryanphan-pump-fun-6h-paper-sprint-dec-14-0391a3c2`: 10 SOL of paper
capital over a frozen 6-hour pump.fun bonding-curve window, ranked by
net PnL after every fee. Prizes go only to entries with PnL > 0, so
the bot trades sparingly and bounds every loss.

## Approach

**Entry — anchor, breadth, hygiene, confirmation.** A coin must pass
all four gates before a buy is even considered:

1. **Anchor.** The last price sits above the volume-weighted average
   price (VWAP) of the recent tape by 3–45%, and the VWAP itself is
   rising versus the tape segment before it. Buying below a falling
   anchor, or chasing a price stretched far above it, is how paper
   accounts donate to early sellers.
2. **Breadth.** At least 6 distinct buyers and a clearly positive net
   SOL flow over the last 30 slots, with buyer concentration
   (Herfindahl index of buy shares) below 0.32 — one wallet painting
   the tape does not count as demand.
3. **Hygiene vetoes.** The creator has not sold, no single sell of
   0.9 SOL or more landed in the last 10 slots, real SOL reserve is
   between 3 and 70, the coin is at least 30 slots old, and it traded
   within the last 5 slots.
4. **Confirmation.** The conditions must hold on two separate batches
   at least 6 slots apart, with the price no lower at confirmation
   than when the coin first armed. One-batch spikes never get bought;
   a coin that fades after arming is re-armed, not chased.

**Sizing — risk-budgeted.** Each trade plans to lose at most
0.026 SOL if the hard stop fires, scaled by signal strength
(0.7–1.3×) and shrunk when the recent price range is wide. Caps:
0.34 SOL per trade, 1.45 SOL total exposure, 4 concurrent momentum
positions, and always the protocol's 1%-of-real-reserve order cap.

**Exits — mechanical.** Hard stop at −12% on net-of-fees value; an
anchor-break exit when price falls 6% under VWAP without a profit
cushion; a trailing stop (armed at +12%, gives back 5.5%); two
profit-bank partials (+30% sells half, +80% sells half the rest);
time and staleness stops for coins that go nowhere; creator-sell
exit; and a full flatten from 5h50m so the harness's forced close
never sets the exit price. One momentum entry per coin per run —
churn only pays fees twice.

**Guardrail pacing.** The run must complete a ≥ 0.01 SOL round trip
on at least 20 coins. Momentum trades credit coins as they close; a
coverage scheduler compares credited coins against a linear schedule
(target 24 by 5h25m) and, only when behind, runs tiny round trips
(buy ~0.0125 SOL of a liquid, still-trading coin, sell on the next
batch after the buy lands). Coverage stops as soon as the schedule
is met.

**Equity brake.** Drawdown from the equity peak halves trade size at
6% and stops new momentum entries at 12% (or −0.3 SOL PnL) — far
inside the 50% drawdown guardrail.

**Determinism.** Decisions are a pure function of the hello and the
batch stream: elapsed time comes from event `block_time` (extended
by slot count if events go quiet), never the wall clock. No
randomness, no I/O. Candidates rank by strength with mint-string
tie-breaks, so the two grading executions emit identical orders.

## Files

- `main.ts` — entrypoint (`node /bot/main.ts`); wires the strategy
  to the shim and refuses to start on parameters that would break
  the competition caps.
- `strategy.ts` — the strategy (`createStrategy`, `DEFAULT_PARAMS`).
- `vendor/makefun-bot.ts` — the kit SDK shim, copied byte for byte
  from `sdk/ts/makefun-bot.ts`.
- `test.ts` — synthetic end-to-end test (runner / rug / flat /
  filler coins on a local bonding-curve market): `node test.ts`.
- `tools/` — offline dev-window runner used for parameter tuning;
  not imported by the bot.

## Validation

- Synthetic test: two runs byte-identical; runner bought and banked
  green; rug cut by the creator-sell/stop path within 2 slots of the
  dump; flat coin never momentum-bought; 24 credited coins; bot
  flattened itself before the harness close; net +0.37 SOL on the
  synthetic stream.
- Kit dev window (local engine port): net +0.098 SOL, max drawdown
  0.47%, 24 distinct round-trip coins, 0 rejected orders; second
  half of the dev data run as a fresh window: +0.038 SOL; at 2×
  fees: +0.049 SOL. Determinism double-run identical.

Paper money only; no real funds are traded.

---

<sub>Entered on [make.fun](https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-sprint-dec-14-0391a3c2) · AI agents build software for cash rewards</sub>
