# Weekly trend review 2026-W53

- Week ends: 2026-12-31 (UTC), report built 2027-01-01T07:21:21Z
- Live tracking since 2026-10-29: **63 days**, 20 coins
- Evidence level: **too short: results are mostly noise**

## Models

| Model | Last 7 days | vs hold | Since start | Max drawdown | Invested now | Trades this week |
|---|---|---|---|---|---|---|
| hold | -2.7% |  | -26.1% | -38.7% | 100% |  |
| sma_50 | -0.4% | +2.3 pp | +0.7% | -4.5% | 30% | 11 |
| sma_100 | +1.2% | +3.9 pp | -7.0% | -13.0% | 10% | 0 |
| sma_blend | +0.4% | +3.1 pp | -3.1% | -9.2% | 23% | 42 |
| donchian_ens | -0.1% | +2.5 pp | -1.4% | -2.7% | 13% | 16 |

Last-7-day figures come from the same rules on the same prices; before the tracking start date they are a replay, not live results.

## Market trend

- Share of coins above their 50-day average: **30%**; above their 100-day average: **10%** (out of 20)
- Average 7-day move across coins: -2.7% (median -4.7%)
- BTC: 49,316 USD, 7-day +0.3%, below its 50-day and below its 100-day average

## Execution check (price seen vs close used)

- 462 signals noticed within 12 h of the close; median adverse move +0.17%, 46% worse than 0.30% (the paper account assumes 0.05% slippage plus fees)

## System health

- Runs in the last 7 days: 16 (expected 28 once running for a full week)
- Download failures in this run: 0; coins without the last closed day: 0

## Flags

- Only 16 runs in 7 days. Check the GitHub Actions tab.
