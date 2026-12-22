# Weekly trend review 2026-W52

- Week ends: 2026-12-21 (UTC), report built 2026-12-22T14:25:42Z
- Live tracking since 2026-10-29: **53 days**, 20 coins
- Evidence level: **too short: results are mostly noise**

## Models

| Model | Last 7 days | vs hold | Since start | Max drawdown | Invested now | Trades this week |
|---|---|---|---|---|---|---|
| hold | +5.5% |  | -29.3% | -38.7% | 100% |  |
| sma_50 | +1.7% | -3.8 pp | -1.7% | -4.5% | 15% | 2 |
| sma_100 | +0.4% | -5.1 pp | -10.3% | -13.0% | 10% | 2 |
| sma_blend | +1.6% | -3.9 pp | -6.2% | -9.2% | 18% | 40 |
| donchian_ens | -0.4% | -5.9 pp | -2.5% | -2.7% | 15% | 30 |

Last-7-day figures come from the same rules on the same prices; before the tracking start date they are a replay, not live results.

## Market trend

- Share of coins above their 50-day average: **15%**; above their 100-day average: **10%** (out of 20)
- Average 7-day move across coins: +5.7% (median +4.6%)
- BTC: 44,996 USD, 7-day -1.5%, below its 50-day and below its 100-day average

## Execution check (price seen vs close used)

- 373 signals noticed within 12 h of the close; median adverse move +0.17%, 46% worse than 0.30% (the paper account assumes 0.05% slippage plus fees)

## System health

- Runs in the last 7 days: 18 (expected 28 once running for a full week)
- Download failures in this run: 0; coins without the last closed day: 0

## Flags

- Only 18 runs in 7 days. Check the GitHub Actions tab.
