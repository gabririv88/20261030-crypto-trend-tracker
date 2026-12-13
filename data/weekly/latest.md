# Weekly trend review 2026-W50

- Week ends: 2026-12-12 (UTC), report built 2026-12-13T04:44:40Z
- Live tracking since 2026-10-29: **44 days**, 20 coins
- Evidence level: **too short: results are mostly noise**

## Models

| Model | Last 7 days | vs hold | Since start | Max drawdown | Invested now | Trades this week |
|---|---|---|---|---|---|---|
| hold | +1.2% |  | -31.1% | -38.7% | 100% |  |
| sma_50 | -3.2% | -4.5 pp | -3.4% | -4.5% | 0% | 4 |
| sma_100 | -2.4% | -3.6 pp | -10.6% | -13.0% | 0% | 6 |
| sma_blend | -2.9% | -4.1 pp | -7.8% | -9.2% | 4% | 21 |
| donchian_ens | -0.9% | -2.2 pp | -2.1% | -2.4% | 1% | 4 |

Last-7-day figures come from the same rules on the same prices; before the tracking start date they are a replay, not live results.

## Market trend

- Share of coins above their 50-day average: **0%**; above their 100-day average: **0%** (out of 20)
- Average 7-day move across coins: +1.7% (median +3.9%)
- BTC: 47,606 USD, 7-day +10.7%, below its 50-day and below its 100-day average

## Execution check (price seen vs close used)

- 299 signals noticed within 12 h of the close; median adverse move +0.17%, 46% worse than 0.30% (the paper account assumes 0.05% slippage plus fees)

## System health

- Runs in the last 7 days: 11 (expected 28 once running for a full week)
- Download failures in this run: 0; coins without the last closed day: 0

## Flags

- Only 11 runs in 7 days. Check the GitHub Actions tab.
