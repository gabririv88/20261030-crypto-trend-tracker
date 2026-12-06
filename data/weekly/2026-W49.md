# Weekly trend review 2026-W49

- Week ends: 2026-12-05 (UTC), report built 2026-12-06T20:45:45Z
- Live tracking since 2026-10-29: **37 days**, 20 coins
- Evidence level: **too short: results are mostly noise**

## Models

| Model | Last 7 days | vs hold | Since start | Max drawdown | Invested now | Trades this week |
|---|---|---|---|---|---|---|
| hold | -10.7% |  | -31.9% | -38.7% | 100% |  |
| sma_50 | -0.7% | +10.0 pp | -0.1% | -1.2% | 10% | 3 |
| sma_100 | -0.6% | +10.1 pp | -8.4% | -10.9% | 10% | 3 |
| sma_blend | -0.7% | +10.0 pp | -5.0% | -7.0% | 10% | 19 |
| donchian_ens | -0.5% | +10.2 pp | -1.2% | -1.4% | 2% | 8 |

Last-7-day figures come from the same rules on the same prices; before the tracking start date they are a replay, not live results.

## Market trend

- Share of coins above their 50-day average: **10%**; above their 100-day average: **10%** (out of 20)
- Average 7-day move across coins: -9.9% (median -17.2%)
- BTC: 43,023 USD, 7-day -27.5%, below its 50-day and below its 100-day average

## Execution check (price seen vs close used)

- 270 signals noticed within 12 h of the close; median adverse move +0.18%, 46% worse than 0.30% (the paper account assumes 0.05% slippage plus fees)

## System health

- Runs in the last 7 days: 10 (expected 28 once running for a full week)
- Download failures in this run: 0; coins without the last closed day: 0

## Flags

- Only 10 runs in 7 days. Check the GitHub Actions tab.
