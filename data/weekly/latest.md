# Weekly trend review 2026-W53

- Week ends: 2026-12-29 (UTC), report built 2026-12-30T06:54:59Z
- Live tracking since 2026-10-29: **61 days**, 20 coins
- Evidence level: **too short: results are mostly noise**

## Models

| Model | Last 7 days | vs hold | Since start | Max drawdown | Invested now | Trades this week |
|---|---|---|---|---|---|---|
| hold | -1.9% |  | -27.9% | -38.7% | 100% |  |
| sma_50 | +0.3% | +2.2 pp | -0.5% | -4.5% | 15% | 6 |
| sma_100 | +1.3% | +3.2 pp | -8.3% | -13.0% | 10% | 0 |
| sma_blend | +0.7% | +2.6 pp | -4.6% | -9.2% | 17% | 32 |
| donchian_ens | +0.4% | +2.4 pp | -1.6% | -2.7% | 9% | 16 |

Last-7-day figures come from the same rules on the same prices; before the tracking start date they are a replay, not live results.

## Market trend

- Share of coins above their 50-day average: **15%**; above their 100-day average: **10%** (out of 20)
- Average 7-day move across coins: -2.0% (median -3.5%)
- BTC: 48,029 USD, 7-day +0.1%, below its 50-day and below its 100-day average

## Execution check (price seen vs close used)

- 437 signals noticed within 12 h of the close; median adverse move +0.12%, 45% worse than 0.30% (the paper account assumes 0.05% slippage plus fees)

## System health

- Runs in the last 7 days: 18 (expected 28 once running for a full week)
- Download failures in this run: 0; coins without the last closed day: 0

## Flags

- Only 18 runs in 7 days. Check the GitHub Actions tab.
