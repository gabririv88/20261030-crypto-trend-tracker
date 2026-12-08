# Weekly trend review 2026-W50

- Week ends: 2026-12-07 (UTC), report built 2026-12-08T18:52:26Z
- Live tracking since 2026-10-29: **39 days**, 20 coins
- Evidence level: **too short: results are mostly noise**

## Models

| Model | Last 7 days | vs hold | Since start | Max drawdown | Invested now | Trades this week |
|---|---|---|---|---|---|---|
| hold | -8.7% |  | -29.8% | -38.7% | 100% |  |
| sma_50 | -1.2% | +7.6 pp | -0.9% | -2.0% | 10% | 3 |
| sma_100 | -1.1% | +7.6 pp | -9.2% | -11.7% | 10% | 5 |
| sma_blend | -1.2% | +7.5 pp | -5.8% | -7.2% | 10% | 20 |
| donchian_ens | -0.8% | +8.0 pp | -1.6% | -1.8% | 2% | 7 |

Last-7-day figures come from the same rules on the same prices; before the tracking start date they are a replay, not live results.

## Market trend

- Share of coins above their 50-day average: **10%**; above their 100-day average: **10%** (out of 20)
- Average 7-day move across coins: -9.1% (median -15.2%)
- BTC: 47,399 USD, 7-day -20.4%, below its 50-day and below its 100-day average

## Execution check (price seen vs close used)

- 276 signals noticed within 12 h of the close; median adverse move +0.17%, 45% worse than 0.30% (the paper account assumes 0.05% slippage plus fees)

## System health

- Runs in the last 7 days: 11 (expected 28 once running for a full week)
- Download failures in this run: 0; coins without the last closed day: 0

## Flags

- Only 11 runs in 7 days. Check the GitHub Actions tab.
