# Weekly trend review 2026-W50

- Week ends: 2026-12-10 (UTC), report built 2026-12-11T15:28:27Z
- Live tracking since 2026-10-29: **42 days**, 20 coins
- Evidence level: **too short: results are mostly noise**

## Models

| Model | Last 7 days | vs hold | Since start | Max drawdown | Invested now | Trades this week |
|---|---|---|---|---|---|---|
| hold | -7.7% |  | -31.4% | -38.7% | 100% |  |
| sma_50 | -2.4% | +5.3 pp | -2.5% | -3.6% | 10% | 4 |
| sma_100 | -2.4% | +5.4 pp | -10.6% | -13.0% | 0% | 8 |
| sma_blend | -2.5% | +5.2 pp | -7.3% | -8.7% | 8% | 24 |
| donchian_ens | -1.2% | +6.5 pp | -2.1% | -2.4% | 0% | 6 |

Last-7-day figures come from the same rules on the same prices; before the tracking start date they are a replay, not live results.

## Market trend

- Share of coins above their 50-day average: **10%**; above their 100-day average: **0%** (out of 20)
- Average 7-day move across coins: -9.2% (median -10.5%)
- BTC: 46,884 USD, 7-day -11.1%, below its 50-day and below its 100-day average

## Execution check (price seen vs close used)

- 291 signals noticed within 12 h of the close; median adverse move +0.17%, 46% worse than 0.30% (the paper account assumes 0.05% slippage plus fees)

## System health

- Runs in the last 7 days: 12 (expected 28 once running for a full week)
- Download failures in this run: 0; coins without the last closed day: 0

## Flags

- Only 12 runs in 7 days. Check the GitHub Actions tab.
