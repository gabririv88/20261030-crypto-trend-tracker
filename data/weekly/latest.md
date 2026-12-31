# Weekly trend review 2026-W53

- Week ends: 2026-12-30 (UTC), report built 2026-12-31T20:01:14Z
- Live tracking since 2026-10-29: **62 days**, 20 coins
- Evidence level: **too short: results are mostly noise**

## Models

| Model | Last 7 days | vs hold | Since start | Max drawdown | Invested now | Trades this week |
|---|---|---|---|---|---|---|
| hold | +3.2% |  | -24.6% | -38.7% | 100% |  |
| sma_50 | +1.6% | -1.6 pp | +1.3% | -4.5% | 30% | 9 |
| sma_100 | +2.4% | -0.9 pp | -7.0% | -13.0% | 10% | 0 |
| sma_blend | +2.3% | -0.9 pp | -2.8% | -9.2% | 25% | 43 |
| donchian_ens | +0.8% | -2.5 pp | -1.1% | -2.7% | 14% | 17 |

Last-7-day figures come from the same rules on the same prices; before the tracking start date they are a replay, not live results.

## Market trend

- Share of coins above their 50-day average: **30%**; above their 100-day average: **10%** (out of 20)
- Average 7-day move across coins: +3.2% (median +0.6%)
- BTC: 49,949 USD, 7-day +6.3%, below its 50-day and below its 100-day average

## Execution check (price seen vs close used)

- 454 signals noticed within 12 h of the close; median adverse move +0.18%, 46% worse than 0.30% (the paper account assumes 0.05% slippage plus fees)

## System health

- Runs in the last 7 days: 17 (expected 28 once running for a full week)
- Download failures in this run: 0; coins without the last closed day: 0

## Flags

- Only 17 runs in 7 days. Check the GitHub Actions tab.
