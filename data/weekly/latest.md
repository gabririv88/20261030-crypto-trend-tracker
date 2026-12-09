# Weekly trend review 2026-W50

- Week ends: 2026-12-08 (UTC), report built 2026-12-09T11:44:48Z
- Live tracking since 2026-10-29: **40 days**, 20 coins
- Evidence level: **too short: results are mostly noise**

## Models

| Model | Last 7 days | vs hold | Since start | Max drawdown | Invested now | Trades this week |
|---|---|---|---|---|---|---|
| hold | -7.9% |  | -29.4% | -38.7% | 100% |  |
| sma_50 | -1.9% | +6.0 pp | -1.5% | -2.6% | 5% | 4 |
| sma_100 | -1.8% | +6.1 pp | -9.8% | -12.2% | 5% | 6 |
| sma_blend | -1.9% | +6.0 pp | -6.3% | -7.7% | 10% | 19 |
| donchian_ens | -1.0% | +6.9 pp | -1.8% | -2.0% | 3% | 7 |

Last-7-day figures come from the same rules on the same prices; before the tracking start date they are a replay, not live results.

## Market trend

- Share of coins above their 50-day average: **5%**; above their 100-day average: **5%** (out of 20)
- Average 7-day move across coins: -8.4% (median -14.0%)
- BTC: 47,284 USD, 7-day -20.7%, below its 50-day and below its 100-day average

## Execution check (price seen vs close used)

- 281 signals noticed within 12 h of the close; median adverse move +0.11%, 44% worse than 0.30% (the paper account assumes 0.05% slippage plus fees)

## System health

- Runs in the last 7 days: 11 (expected 28 once running for a full week)
- Download failures in this run: 0; coins without the last closed day: 0

## Flags

- Only 11 runs in 7 days. Check the GitHub Actions tab.
