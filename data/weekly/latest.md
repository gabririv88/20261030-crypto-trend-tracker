# Weekly trend review 2026-W53

- Week ends: 2026-12-28 (UTC), report built 2026-12-29T20:14:04Z
- Live tracking since 2026-10-29: **60 days**, 20 coins
- Evidence level: **too short: results are mostly noise**

## Models

| Model | Last 7 days | vs hold | Since start | Max drawdown | Invested now | Trades this week |
|---|---|---|---|---|---|---|
| hold | +3.7% |  | -26.6% | -38.7% | 100% |  |
| sma_50 | +1.7% | -2.0 pp | +0.0% | -4.5% | 25% | 4 |
| sma_100 | +2.0% | -1.7 pp | -8.5% | -13.0% | 10% | 0 |
| sma_blend | +2.0% | -1.7 pp | -4.3% | -9.2% | 22% | 33 |
| donchian_ens | +1.2% | -2.5 pp | -1.3% | -2.7% | 12% | 13 |

Last-7-day figures come from the same rules on the same prices; before the tracking start date they are a replay, not live results.

## Market trend

- Share of coins above their 50-day average: **25%**; above their 100-day average: **10%** (out of 20)
- Average 7-day move across coins: +3.6% (median +1.7%)
- BTC: 48,965 USD, 7-day +8.8%, below its 50-day and below its 100-day average

## Execution check (price seen vs close used)

- 423 signals noticed within 12 h of the close; median adverse move +0.17%, 46% worse than 0.30% (the paper account assumes 0.05% slippage plus fees)

## System health

- Runs in the last 7 days: 19 (expected 28 once running for a full week)
- Download failures in this run: 0; coins without the last closed day: 0

## Flags

- Only 19 runs in 7 days. Check the GitHub Actions tab.
