# Weekly trend review 2026-W48

- Week ends: 2026-11-28 (UTC), report built 2026-11-29T20:44:21Z
- Live tracking since 2026-10-29: **30 days**, 20 coins
- Evidence level: **too short: results are mostly noise**

## Models

| Model | Last 7 days | vs hold | Since start | Max drawdown | Invested now | Trades this week |
|---|---|---|---|---|---|---|
| hold | +0.6% |  | -23.7% | -29.3% | 100% |  |
| sma_50 | +0.3% | -0.3 pp | +0.6% | -0.6% | 5% | 0 |
| sma_100 | -0.0% | -0.7 pp | -8.0% | -10.7% | 5% | 4 |
| sma_blend | +0.3% | -0.4 pp | -4.3% | -6.5% | 7% | 8 |
| donchian_ens | +0.1% | -0.6 pp | -0.7% | -1.2% | 2% | 3 |

Last-7-day figures come from the same rules on the same prices; before the tracking start date they are a replay, not live results.

## Market trend

- Share of coins above their 50-day average: **5%**; above their 100-day average: **5%** (out of 20)
- Average 7-day move across coins: +0.5% (median +0.8%)
- BTC: 59,316 USD, 7-day -1.3%, below its 50-day and below its 100-day average

## Execution check (price seen vs close used)

- 237 signals noticed within 12 h of the close; median adverse move +0.19%, 46% worse than 0.30% (the paper account assumes 0.05% slippage plus fees)

## System health

- Runs in the last 7 days: 14 (expected 28 once running for a full week)
- Download failures in this run: 0; coins without the last closed day: 0

## Flags

- Only 14 runs in 7 days. Check the GitHub Actions tab.
