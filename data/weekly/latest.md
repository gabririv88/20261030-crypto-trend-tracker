# Weekly trend review 2026-W49

- Week ends: 2026-12-06 (UTC), report built 2026-12-07T08:40:35Z
- Live tracking since 2026-10-29: **38 days**, 20 coins
- Evidence level: **too short: results are mostly noise**

## Models

| Model | Last 7 days | vs hold | Since start | Max drawdown | Invested now | Trades this week |
|---|---|---|---|---|---|---|
| hold | -6.3% |  | -29.1% | -38.7% | 100% |  |
| sma_50 | -1.1% | +5.2 pp | -0.6% | -1.7% | 10% | 3 |
| sma_100 | -1.0% | +5.4 pp | -8.8% | -11.3% | 5% | 4 |
| sma_blend | -1.0% | +5.3 pp | -5.4% | -7.0% | 10% | 22 |
| donchian_ens | -0.7% | +5.7 pp | -1.4% | -1.6% | 2% | 8 |

Last-7-day figures come from the same rules on the same prices; before the tracking start date they are a replay, not live results.

## Market trend

- Share of coins above their 50-day average: **10%**; above their 100-day average: **5%** (out of 20)
- Average 7-day move across coins: -6.3% (median -11.5%)
- BTC: 46,391 USD, 7-day -22.6%, below its 50-day and below its 100-day average

## Execution check (price seen vs close used)

- 274 signals noticed within 12 h of the close; median adverse move +0.17%, 46% worse than 0.30% (the paper account assumes 0.05% slippage plus fees)

## System health

- Runs in the last 7 days: 11 (expected 28 once running for a full week)
- Download failures in this run: 0; coins without the last closed day: 0

## Flags

- Only 11 runs in 7 days. Check the GitHub Actions tab.
