# Weekly trend review 2026-W52

- Week ends: 2026-12-26 (UTC), report built 2026-12-27T22:31:34Z
- Live tracking since 2026-10-29: **58 days**, 20 coins
- Evidence level: **too short: results are mostly noise**

## Models

| Model | Last 7 days | vs hold | Since start | Max drawdown | Invested now | Trades this week |
|---|---|---|---|---|---|---|
| hold | -1.1% |  | -25.3% | -38.7% | 100% |  |
| sma_50 | +2.5% | +3.6 pp | +0.5% | -4.5% | 20% | 1 |
| sma_100 | +1.6% | +2.8 pp | -8.5% | -13.0% | 10% | 1 |
| sma_blend | +2.0% | +3.1 pp | -4.1% | -9.2% | 24% | 36 |
| donchian_ens | -0.1% | +1.1 pp | -1.3% | -2.7% | 16% | 15 |

Last-7-day figures come from the same rules on the same prices; before the tracking start date they are a replay, not live results.

## Market trend

- Share of coins above their 50-day average: **20%**; above their 100-day average: **10%** (out of 20)
- Average 7-day move across coins: -1.0% (median -2.0%)
- BTC: 49,304 USD, 7-day +4.8%, below its 50-day and below its 100-day average

## Execution check (price seen vs close used)

- 405 signals noticed within 12 h of the close; median adverse move +0.16%, 46% worse than 0.30% (the paper account assumes 0.05% slippage plus fees)

## System health

- Runs in the last 7 days: 19 (expected 28 once running for a full week)
- Download failures in this run: 0; coins without the last closed day: 0

## Flags

- Only 19 runs in 7 days. Check the GitHub Actions tab.
