# Weekly trend review 2026-W48

- Week ends: 2026-11-29 (UTC), report built 2026-11-30T08:45:45Z
- Live tracking since 2026-10-29: **31 days**, 20 coins
- Evidence level: **too short: results are mostly noise**

## Models

| Model | Last 7 days | vs hold | Since start | Max drawdown | Invested now | Trades this week |
|---|---|---|---|---|---|---|
| hold | -1.8% |  | -24.3% | -29.3% | 100% |  |
| sma_50 | -0.0% | +1.8 pp | +0.5% | -0.6% | 5% | 0 |
| sma_100 | -0.4% | +1.4 pp | -8.0% | -10.7% | 5% | 4 |
| sma_blend | -0.2% | +1.6 pp | -4.5% | -6.5% | 7% | 8 |
| donchian_ens | -0.1% | +1.8 pp | -0.8% | -1.2% | 2% | 2 |

Last-7-day figures come from the same rules on the same prices; before the tracking start date they are a replay, not live results.

## Market trend

- Share of coins above their 50-day average: **5%**; above their 100-day average: **5%** (out of 20)
- Average 7-day move across coins: -1.9% (median -1.9%)
- BTC: 59,939 USD, 7-day -2.0%, below its 50-day and below its 100-day average

## Execution check (price seen vs close used)

- 237 signals noticed within 12 h of the close; median adverse move +0.19%, 46% worse than 0.30% (the paper account assumes 0.05% slippage plus fees)

## System health

- Runs in the last 7 days: 14 (expected 28 once running for a full week)
- Download failures in this run: 0; coins without the last closed day: 0

## Flags

- Only 14 runs in 7 days. Check the GitHub Actions tab.
