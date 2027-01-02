# Weekly trend review 2026-W53

- Week ends: 2027-01-01 (UTC), report built 2027-01-02T06:51:35Z
- Live tracking since 2026-10-29: **64 days**, 20 coins
- Evidence level: **too short: results are mostly noise**

## Models

| Model | Last 7 days | vs hold | Since start | Max drawdown | Invested now | Trades this week |
|---|---|---|---|---|---|---|
| hold | -3.7% |  | -27.0% | -38.7% | 100% |  |
| sma_50 | -0.3% | +3.4 pp | +0.3% | -4.5% | 25% | 11 |
| sma_100 | +1.6% | +5.3 pp | -7.0% | -13.0% | 10% | 0 |
| sma_blend | +0.6% | +4.2 pp | -3.4% | -9.2% | 22% | 43 |
| donchian_ens | -0.0% | +3.6 pp | -1.3% | -2.7% | 12% | 18 |

Last-7-day figures come from the same rules on the same prices; before the tracking start date they are a replay, not live results.

## Market trend

- Share of coins above their 50-day average: **25%**; above their 100-day average: **10%** (out of 20)
- Average 7-day move across coins: -3.6% (median -5.8%)
- BTC: 47,320 USD, 7-day -5.1%, below its 50-day and below its 100-day average

## Execution check (price seen vs close used)

- 472 signals noticed within 12 h of the close; median adverse move +0.19%, 47% worse than 0.30% (the paper account assumes 0.05% slippage plus fees)

## System health

- Runs in the last 7 days: 16 (expected 28 once running for a full week)
- Download failures in this run: 0; coins without the last closed day: 0

## Flags

- Only 16 runs in 7 days. Check the GitHub Actions tab.
