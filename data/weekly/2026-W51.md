# Weekly trend review 2026-W51

- Week ends: 2026-12-16 (UTC), report built 2026-12-17T13:33:06Z
- Live tracking since 2026-10-29: **48 days**, 20 coins
- Evidence level: **too short: results are mostly noise**

## Models

| Model | Last 7 days | vs hold | Since start | Max drawdown | Invested now | Trades this week |
|---|---|---|---|---|---|---|
| hold | -7.1% |  | -33.2% | -38.7% | 100% |  |
| sma_50 | -1.2% | +5.9 pp | -3.3% | -4.5% | 10% | 6 |
| sma_100 | -0.3% | +6.8 pp | -10.6% | -13.0% | 5% | 2 |
| sma_blend | -1.0% | +6.1 pp | -7.7% | -9.2% | 10% | 23 |
| donchian_ens | -0.0% | +7.1 pp | -2.1% | -2.4% | 1% | 3 |

Last-7-day figures come from the same rules on the same prices; before the tracking start date they are a replay, not live results.

## Market trend

- Share of coins above their 50-day average: **10%**; above their 100-day average: **5%** (out of 20)
- Average 7-day move across coins: -7.1% (median -7.9%)
- BTC: 43,982 USD, 7-day -12.8%, below its 50-day and below its 100-day average

## Execution check (price seen vs close used)

- 309 signals noticed within 12 h of the close; median adverse move +0.19%, 47% worse than 0.30% (the paper account assumes 0.05% slippage plus fees)

## System health

- Runs in the last 7 days: 11 (expected 28 once running for a full week)
- Download failures in this run: 0; coins without the last closed day: 0

## Flags

- Only 11 runs in 7 days. Check the GitHub Actions tab.
