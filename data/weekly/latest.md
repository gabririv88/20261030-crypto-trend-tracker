# Weekly trend review 2026-W50

- Week ends: 2026-12-11 (UTC), report built 2026-12-12T09:48:33Z
- Live tracking since 2026-10-29: **43 days**, 20 coins
- Evidence level: **too short: results are mostly noise**

## Models

| Model | Last 7 days | vs hold | Since start | Max drawdown | Invested now | Trades this week |
|---|---|---|---|---|---|---|
| hold | +6.9% |  | -31.2% | -38.7% | 100% |  |
| sma_50 | -2.9% | -9.8 pp | -3.0% | -4.1% | 5% | 5 |
| sma_100 | -2.4% | -9.3 pp | -10.6% | -13.0% | 0% | 8 |
| sma_blend | -2.1% | -9.1 pp | -7.5% | -9.0% | 6% | 22 |
| donchian_ens | -1.0% | -7.9 pp | -2.1% | -2.4% | 1% | 5 |

Last-7-day figures come from the same rules on the same prices; before the tracking start date they are a replay, not live results.

## Market trend

- Share of coins above their 50-day average: **5%**; above their 100-day average: **0%** (out of 20)
- Average 7-day move across coins: +5.1% (median +3.6%)
- BTC: 46,935 USD, 7-day +3.3%, below its 50-day and below its 100-day average

## Execution check (price seen vs close used)

- 295 signals noticed within 12 h of the close; median adverse move +0.16%, 45% worse than 0.30% (the paper account assumes 0.05% slippage plus fees)

## System health

- Runs in the last 7 days: 11 (expected 28 once running for a full week)
- Download failures in this run: 0; coins without the last closed day: 0

## Flags

- Only 11 runs in 7 days. Check the GitHub Actions tab.
