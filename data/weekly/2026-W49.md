# Weekly trend review 2026-W49

- Week ends: 2026-12-02 (UTC), report built 2026-12-03T07:55:57Z
- Live tracking since 2026-10-29: **34 days**, 20 coins
- Evidence level: **too short: results are mostly noise**

## Models

| Model | Last 7 days | vs hold | Since start | Max drawdown | Invested now | Trades this week |
|---|---|---|---|---|---|---|
| hold | -3.7% |  | -25.1% | -29.3% | 100% |  |
| sma_50 | -1.1% | +2.6 pp | +0.0% | -1.1% | 5% | 0 |
| sma_100 | -1.1% | +2.6 pp | -8.4% | -10.9% | 0% | 1 |
| sma_blend | -1.2% | +2.5 pp | -4.9% | -6.5% | 6% | 11 |
| donchian_ens | -0.5% | +3.2 pp | -0.9% | -1.2% | 0% | 5 |

Last-7-day figures come from the same rules on the same prices; before the tracking start date they are a replay, not live results.

## Market trend

- Share of coins above their 50-day average: **5%**; above their 100-day average: **0%** (out of 20)
- Average 7-day move across coins: -3.6% (median -2.3%)
- BTC: 58,857 USD, 7-day -2.5%, below its 50-day and below its 100-day average

## Execution check (price seen vs close used)

- 249 signals noticed within 12 h of the close; median adverse move +0.19%, 47% worse than 0.30% (the paper account assumes 0.05% slippage plus fees)

## System health

- Runs in the last 7 days: 12 (expected 28 once running for a full week)
- Download failures in this run: 0; coins without the last closed day: 0

## Flags

- Only 12 runs in 7 days. Check the GitHub Actions tab.
