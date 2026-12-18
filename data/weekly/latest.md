# Weekly trend review 2026-W51

- Week ends: 2026-12-17 (UTC), report built 2026-12-18T13:06:06Z
- Live tracking since 2026-10-29: **49 days**, 20 coins
- Evidence level: **too short: results are mostly noise**

## Models

| Model | Last 7 days | vs hold | Since start | Max drawdown | Invested now | Trades this week |
|---|---|---|---|---|---|---|
| hold | +2.1% |  | -30.0% | -38.7% | 100% |  |
| sma_50 | -0.3% | -2.4 pp | -2.8% | -4.5% | 10% | 6 |
| sma_100 | +0.3% | -1.9 pp | -10.4% | -13.0% | 5% | 1 |
| sma_blend | +0.0% | -2.1 pp | -7.2% | -9.2% | 13% | 24 |
| donchian_ens | +0.1% | -2.1 pp | -2.1% | -2.4% | 6% | 6 |

Last-7-day figures come from the same rules on the same prices; before the tracking start date they are a replay, not live results.

## Market trend

- Share of coins above their 50-day average: **10%**; above their 100-day average: **5%** (out of 20)
- Average 7-day move across coins: +2.1% (median +1.0%)
- BTC: 44,771 USD, 7-day -4.5%, below its 50-day and below its 100-day average

## Execution check (price seen vs close used)

- 318 signals noticed within 12 h of the close; median adverse move +0.24%, 48% worse than 0.30% (the paper account assumes 0.05% slippage plus fees)

## System health

- Runs in the last 7 days: 13 (expected 28 once running for a full week)
- Download failures in this run: 0; coins without the last closed day: 0

## Flags

- Only 13 runs in 7 days. Check the GitHub Actions tab.
