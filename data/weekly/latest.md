# Weekly trend review 2026-W49

- Week ends: 2026-12-04 (UTC), report built 2026-12-05T20:44:32Z
- Live tracking since 2026-10-29: **36 days**, 20 coins
- Evidence level: **too short: results are mostly noise**

## Models

| Model | Last 7 days | vs hold | Since start | Max drawdown | Invested now | Trades this week |
|---|---|---|---|---|---|---|
| hold | -17.5% |  | -35.6% | -38.7% | 100% |  |
| sma_50 | -0.7% | +16.9 pp | -0.1% | -1.2% | 0% | 1 |
| sma_100 | -0.5% | +17.0 pp | -8.4% | -10.9% | 0% | 1 |
| sma_blend | -1.3% | +16.2 pp | -5.6% | -7.0% | 3% | 16 |
| donchian_ens | -0.5% | +17.1 pp | -1.2% | -1.4% | 0% | 7 |

Last-7-day figures come from the same rules on the same prices; before the tracking start date they are a replay, not live results.

## Market trend

- Share of coins above their 50-day average: **0%**; above their 100-day average: **0%** (out of 20)
- Average 7-day move across coins: -17.7% (median -18.8%)
- BTC: 45,443 USD, 7-day -24.1%, below its 50-day and below its 100-day average

## Execution check (price seen vs close used)

- 261 signals noticed within 12 h of the close; median adverse move +0.19%, 46% worse than 0.30% (the paper account assumes 0.05% slippage plus fees)

## System health

- Runs in the last 7 days: 10 (expected 28 once running for a full week)
- Download failures in this run: 0; coins without the last closed day: 0

## Flags

- Only 10 runs in 7 days. Check the GitHub Actions tab.
