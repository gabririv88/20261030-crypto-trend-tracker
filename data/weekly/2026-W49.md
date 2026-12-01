# Weekly trend review 2026-W49

- Week ends: 2026-11-30 (UTC), report built 2026-12-01T02:45:40Z
- Live tracking since 2026-10-29: **32 days**, 20 coins
- Evidence level: **too short: results are mostly noise**

## Models

| Model | Last 7 days | vs hold | Since start | Max drawdown | Invested now | Trades this week |
|---|---|---|---|---|---|---|
| hold | -1.3% |  | -23.0% | -29.3% | 100% |  |
| sma_50 | +0.1% | +1.3 pp | +0.2% | -0.9% | 5% | 0 |
| sma_100 | -0.2% | +1.0 pp | -8.2% | -10.7% | 5% | 1 |
| sma_blend | -0.1% | +1.2 pp | -4.6% | -6.5% | 8% | 8 |
| donchian_ens | +0.0% | +1.3 pp | -0.8% | -1.2% | 2% | 3 |

Last-7-day figures come from the same rules on the same prices; before the tracking start date they are a replay, not live results.

## Market trend

- Share of coins above their 50-day average: **5%**; above their 100-day average: **5%** (out of 20)
- Average 7-day move across coins: -1.3% (median -1.0%)
- BTC: 59,540 USD, 7-day -2.7%, below its 50-day and below its 100-day average

## Execution check (price seen vs close used)

- 241 signals noticed within 12 h of the close; median adverse move +0.19%, 46% worse than 0.30% (the paper account assumes 0.05% slippage plus fees)

## System health

- Runs in the last 7 days: 14 (expected 28 once running for a full week)
- Download failures in this run: 0; coins without the last closed day: 0

## Flags

- Only 14 runs in 7 days. Check the GitHub Actions tab.
