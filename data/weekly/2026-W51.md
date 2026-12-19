# Weekly trend review 2026-W51

- Week ends: 2026-12-18 (UTC), report built 2026-12-19T12:36:06Z
- Live tracking since 2026-10-29: **50 days**, 20 coins
- Evidence level: **too short: results are mostly noise**

## Models

| Model | Last 7 days | vs hold | Since start | Max drawdown | Invested now | Trades this week |
|---|---|---|---|---|---|---|
| hold | +6.4% |  | -26.8% | -38.7% | 100% |  |
| sma_50 | +1.0% | -5.4 pp | -2.0% | -4.5% | 10% | 5 |
| sma_100 | +0.7% | -5.7 pp | -10.0% | -13.0% | 5% | 1 |
| sma_blend | +1.2% | -5.2 pp | -6.4% | -9.2% | 18% | 31 |
| donchian_ens | +0.3% | -6.1 pp | -1.8% | -2.4% | 11% | 11 |

Last-7-day figures come from the same rules on the same prices; before the tracking start date they are a replay, not live results.

## Market trend

- Share of coins above their 50-day average: **10%**; above their 100-day average: **5%** (out of 20)
- Average 7-day move across coins: +6.4% (median +5.7%)
- BTC: 45,697 USD, 7-day -2.6%, below its 50-day and below its 100-day average

## Execution check (price seen vs close used)

- 333 signals noticed within 12 h of the close; median adverse move +0.30%, 50% worse than 0.30% (the paper account assumes 0.05% slippage plus fees)

## System health

- Runs in the last 7 days: 14 (expected 28 once running for a full week)
- Download failures in this run: 0; coins without the last closed day: 0

## Flags

- Only 14 runs in 7 days. Check the GitHub Actions tab.
- Median execution gap is above 0.25%: real costs may be higher than assumed.
