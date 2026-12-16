# Weekly trend review 2026-W51

- Week ends: 2026-12-15 (UTC), report built 2026-12-16T08:44:12Z
- Live tracking since 2026-10-29: **47 days**, 20 coins
- Evidence level: **too short: results are mostly noise**

## Models

| Model | Last 7 days | vs hold | Since start | Max drawdown | Invested now | Trades this week |
|---|---|---|---|---|---|---|
| hold | -5.1% |  | -33.1% | -38.7% | 100% |  |
| sma_50 | -1.7% | +3.5 pp | -3.2% | -4.5% | 10% | 7 |
| sma_100 | -0.9% | +4.2 pp | -10.6% | -13.0% | 0% | 3 |
| sma_blend | -1.3% | +3.9 pp | -7.5% | -9.2% | 8% | 26 |
| donchian_ens | -0.3% | +4.8 pp | -2.1% | -2.4% | 1% | 3 |

Last-7-day figures come from the same rules on the same prices; before the tracking start date they are a replay, not live results.

## Market trend

- Share of coins above their 50-day average: **10%**; above their 100-day average: **0%** (out of 20)
- Average 7-day move across coins: -5.2% (median -5.2%)
- BTC: 44,238 USD, 7-day -6.4%, below its 50-day and below its 100-day average

## Execution check (price seen vs close used)

- 304 signals noticed within 12 h of the close; median adverse move +0.17%, 46% worse than 0.30% (the paper account assumes 0.05% slippage plus fees)

## System health

- Runs in the last 7 days: 10 (expected 28 once running for a full week)
- Download failures in this run: 0; coins without the last closed day: 0

## Flags

- Only 10 runs in 7 days. Check the GitHub Actions tab.
