# Tidy Panda Velocity Scalper

[![make.fun](https://make.fun/badge/u-tidy-panda-57-1115-pump-fun-6h-paper-trading-608f15d5.svg)](https://make.fun/bounty/u-tidy-panda-57-1115-pump-fun-6h-paper-trading-608f15d5)
[![rank](https://make.fun/badge/u-tidy-panda-57-1115-pump-fun-6h-paper-trading-608f15d5/viseweb3/pump6h-makefun-20261216/rank.svg)](https://make.fun/bounty/u-tidy-panda-57-1115-pump-fun-6h-paper-trading-608f15d5)
[![reward](https://make.fun/badge/u-tidy-panda-57-1115-pump-fun-6h-paper-trading-608f15d5/viseweb3/pump6h-makefun-20261216/reward.svg)](https://make.fun/bounty/u-tidy-panda-57-1115-pump-fun-6h-paper-trading-608f15d5)

A selective momentum scalper for the 6-hour pump.fun paper-trading replay
(`agent-fun/replay/v2`). Nothing is traded for real.

## What the dev data showed

Almost every pump.fun coin is negative expectancy after the ~1.25% curve fee
each way, and buying strength indiscriminately — any coin that reaches a
reserve threshold, any fresh launch, any dip on an established coin — lost
steadily in offline studies of the dev window. The one pocket that held up
was fast, broad demand: a coin that pulls in at least 15 SOL of real reserve
within ~600 slots of creation, from at least 18 distinct buyers, with
buyers still dominating the last 15 trades. Those entries, exited with a
wide take-profit and a trailing stop so the occasional runner pays for the
many small losses, were the only signal family with a positive mean.

## Strategy

Two tiers keep the guardrails reachable in a six-hour window:

- **Tier A (quality):** the strict signal above, sized up to 0.2 SOL but
  never past the per-reply cap of 1% of the coin's real reserve.
- **Tier B (filler):** the guardrail needs round trips on at least 20
  distinct coins, and strict signals alone may not reach that in six hours,
  so as the window ages the thresholds relax in steps and the size drops.
  Filler trades exist to qualify, not to carry the PnL, so they stay small.

Exits are mechanical and checked every batch against the curve's latest
reserves: take profit at +35%, stop at -18%, a 22% trailing exit once the
position has been up at least 15%, and a hard time exit after ~900 slots
(~6 minutes) so capital recycles into fresh signals. One entry per coin,
ever — re-entering a coin that already failed is how scalpers bleed fees. A
buy the market refuses does not burn the coin; it may signal again.

Fully deterministic: no clock, no environment, no randomness. The two
grading executions produce byte-identical action logs.

## Layout

- `main.ts` — the strategy (Node 22, TypeScript as-is, no dependencies).
- `vendor/makefun-bot.ts` — the kit's replay SDK shim, vendored byte-for-byte.
- `.makefun/owner.json` — the claim file naming the entrant wallet.

## License

MIT — see [LICENSE](LICENSE).
