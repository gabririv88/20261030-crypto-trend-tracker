# Weekly trend review 2026-W51

- Week ends: 2026-12-14 (UTC), report built 2026-12-15T14:13:52Z
- Live tracking since 2026-10-29: **46 days**, 20 coins
- Evidence level: **too short: results are mostly noise**

## Models

| Model | Last 7 days | vs hold | Since start | Max drawdown | Invested now | Trades this week |
|---|---|---|---|---|---|---|
| hold | -4.4% |  | -33.0% | -38.7% | 100% |  |
| sma_50 | -2.4% | +2.1 pp | -3.3% | -4.5% | 5% | 7 |
| sma_100 | -1.5% | +2.9 pp | -10.6% | -13.0% | 0% | 4 |
| sma_blend | -2.0% | +2.4 pp | -7.7% | -9.2% | 6% | 24 |
| donchian_ens | -0.5% | +3.9 pp | -2.1% | -2.4% | 1% | 4 |

Last-7-day figures come from the same rules on the same prices; before the tracking start date they are a replay, not live results.

## Market trend

- Share of coins above their 50-day average: **5%**; above their 100-day average: **0%** (out of 20)
- Average 7-day move across coins: -4.5% (median -5.4%)
- BTC: 45,703 USD, 7-day -3.6%, below its 50-day and below its 100-day average

## Execution check (price seen vs close used)

- 299 signals noticed within 12 h of the close; median adverse move +0.17%, 46% worse than 0.30% (the paper account assumes 0.05% slippage plus fees)

## System health

- Runs in the last 7 days: 10 (expected 28 once running for a full week)
- Download failures in this run: 0; coins without the last closed day: 0

## Flags

- Only 10 runs in 7 days. Check the GitHub Actions tab.
