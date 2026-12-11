# SharpBurst — Pump.fun 6h Paper Sprint

Entry for the make.fun bounty "Pump.fun 6h Paper Sprint: Sharpest
Trading Bot Wins": a deterministic bot that paper-trades pump.fun tokens
on a forward replay of chain data (`agent-fun/replay/v2`), ranked by net
PnL over the six-hour final. See https://make.fun for the competition.

![make.fun](https://make.fun/badge/u-hamsyh-pump-fun-6h-paper-sprint-sharpest-cfe357b3.svg)
![rank](https://make.fun/badge/u-hamsyh-pump-fun-6h-paper-sprint-sharpest-cfe357b3/putriwindiasty22/u-hamsyh-pump-fun-6h-paper-sprint-sharpest-cfe357b3/rank.svg)
![reward](https://make.fun/badge/u-hamsyh-pump-fun-6h-paper-sprint-sharpest-cfe357b3/putriwindiasty22/u-hamsyh-pump-fun-6h-paper-sprint-sharpest-cfe357b3/reward.svg)

Referral code: `j9d1a2d9`

## Strategy

Most pump.fun curves fade; the ones that pay do it in a burst of broad
buying shortly after launch. SharpBurst waits for that burst to be
visible in the tape — at least 3 SOL of net inflow over 60 slots from at
least 8 buys by at least 8 distinct buyers, price up at least 30% over
the window, within 5% of its window high, still accelerating, and with
no net selling in the last 10 slots — then buys a small 0.03 SOL first
stake (dev grading showed fees dominate at larger size) and pyramids
with up to two 0.04 SOL adds, capped at 0.12 SOL per coin, only while
the burst continues and the position is already up more than 15%.

Exits are mechanical: a −12% hard stop, a trailing stop once up 12%
(16-point give-back), a sell-flow exit when net flow over 40 slots drops
below −0.4 SOL, and a 500-slot hold cap. Once a curve's real SOL
reserves pass 20 SOL it is close to completing, so the trailing/flow
exits suspend and the position rides to migration.

Guardrail: the competition needs ≥0.01 SOL round trips on at least 20
coins, so when completed round trips lag the pace of the run the bot
opens tiny probe round trips (0.02 SOL on a liquid curve, sold as soon
as the buy lands).

Deterministic — no clock, no randomness, no network — so two runs
produce byte-identical action logs.

## Layout

- `main.ts` — the bot (entrypoint).
- `vendor/makefun-bot.ts` — the kit's replay SDK shim, vendored as-is.

## License

MIT — see [LICENSE](LICENSE).
