# Weekly trend review 2026-W51

- Week ends: 2026-12-19 (UTC), report built 2026-12-20T12:41:50Z
- Live tracking since 2026-10-29: **51 days**, 20 coins
- Evidence level: **too short: results are mostly noise**

## Models

| Model | Last 7 days | vs hold | Since start | Max drawdown | Invested now | Trades this week |
|---|---|---|---|---|---|---|
| hold | +9.7% |  | -24.4% | -38.7% | 100% |  |
| sma_50 | +1.5% | -8.2 pp | -1.9% | -4.5% | 15% | 5 |
| sma_100 | +0.7% | -9.0 pp | -9.9% | -13.0% | 5% | 1 |
| sma_blend | +2.0% | -7.7 pp | -5.9% | -9.2% | 23% | 36 |
| donchian_ens | +0.9% | -8.9 pp | -1.3% | -2.4% | 18% | 21 |

Last-7-day figures come from the same rules on the same prices; before the tracking start date they are a replay, not live results.

## Market trend

- Share of coins above their 50-day average: **15%**; above their 100-day average: **5%** (out of 20)
- Average 7-day move across coins: +9.8% (median +7.3%)
- BTC: 47,045 USD, 7-day -1.2%, below its 50-day and below its 100-day average

## Execution check (price seen vs close used)

- 352 signals noticed within 12 h of the close; median adverse move +0.18%, 47% worse than 0.30% (the paper account assumes 0.05% slippage plus fees)

## System health

- Runs in the last 7 days: 16 (expected 28 once running for a full week)
- Download failures in this run: 0; coins without the last closed day: 0

## Flags

- Only 16 runs in 7 days. Check the GitHub Actions tab.
