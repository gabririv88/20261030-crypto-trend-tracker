# Weekly trend review 2026-W50

- Week ends: 2026-12-09 (UTC), report built 2026-12-10T03:24:16Z
- Live tracking since 2026-10-29: **41 days**, 20 coins
- Evidence level: **too short: results are mostly noise**

## Models

| Model | Last 7 days | vs hold | Since start | Max drawdown | Invested now | Trades this week |
|---|---|---|---|---|---|---|
| hold | -3.8% |  | -28.1% | -38.7% | 100% |  |
| sma_50 | -2.1% | +1.7 pp | -2.1% | -3.2% | 10% | 5 |
| sma_100 | -2.1% | +1.8 pp | -10.3% | -12.8% | 5% | 7 |
| sma_blend | -2.0% | +1.8 pp | -6.8% | -8.2% | 11% | 23 |
| donchian_ens | -1.2% | +2.7 pp | -2.1% | -2.3% | 1% | 7 |

Last-7-day figures come from the same rules on the same prices; before the tracking start date they are a replay, not live results.

## Market trend

- Share of coins above their 50-day average: **10%**; above their 100-day average: **5%** (out of 20)
- Average 7-day move across coins: -4.9% (median -9.9%)
- BTC: 50,439 USD, 7-day -14.3%, below its 50-day and below its 100-day average

## Execution check (price seen vs close used)

- 291 signals noticed within 12 h of the close; median adverse move +0.17%, 46% worse than 0.30% (the paper account assumes 0.05% slippage plus fees)

## System health

- Runs in the last 7 days: 12 (expected 28 once running for a full week)
- Download failures in this run: 0; coins without the last closed day: 0

## Flags

- Only 12 runs in 7 days. Check the GitHub Actions tab.
