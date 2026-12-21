# Weekly trend review 2026-W51

- Week ends: 2026-12-20 (UTC), report built 2026-12-21T05:57:22Z
- Live tracking since 2026-10-29: **52 days**, 20 coins
- Evidence level: **too short: results are mostly noise**

## Models

| Model | Last 7 days | vs hold | Since start | Max drawdown | Invested now | Trades this week |
|---|---|---|---|---|---|---|
| hold | +7.2% |  | -25.4% | -38.7% | 100% |  |
| sma_50 | +2.8% | -4.4 pp | -0.7% | -4.5% | 15% | 3 |
| sma_100 | +1.2% | -6.0 pp | -9.5% | -13.0% | 10% | 2 |
| sma_blend | +2.8% | -4.4 pp | -5.1% | -9.2% | 20% | 41 |
| donchian_ens | +0.6% | -6.7 pp | -1.6% | -2.4% | 20% | 24 |

Last-7-day figures come from the same rules on the same prices; before the tracking start date they are a replay, not live results.

## Market trend

- Share of coins above their 50-day average: **15%**; above their 100-day average: **10%** (out of 20)
- Average 7-day move across coins: +7.4% (median +4.4%)
- BTC: 46,403 USD, 7-day -2.5%, below its 50-day and below its 100-day average

## Execution check (price seen vs close used)

- 364 signals noticed within 12 h of the close; median adverse move +0.18%, 47% worse than 0.30% (the paper account assumes 0.05% slippage plus fees)

## System health

- Runs in the last 7 days: 17 (expected 28 once running for a full week)
- Download failures in this run: 0; coins without the last closed day: 0

## Flags

- Only 17 runs in 7 days. Check the GitHub Actions tab.
