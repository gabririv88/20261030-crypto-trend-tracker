# Weekly trend review 2026-W49

- Week ends: 2026-12-01 (UTC), report built 2026-12-02T03:11:31Z
- Live tracking since 2026-10-29: **33 days**, 20 coins
- Evidence level: **too short: results are mostly noise**

## Models

| Model | Last 7 days | vs hold | Since start | Max drawdown | Invested now | Trades this week |
|---|---|---|---|---|---|---|
| hold | +1.5% |  | -23.3% | -29.3% | 100% |  |
| sma_50 | +0.2% | -1.4 pp | +0.4% | -0.9% | 5% | 0 |
| sma_100 | +0.1% | -1.4 pp | -8.1% | -10.7% | 5% | 1 |
| sma_blend | +0.1% | -1.4 pp | -4.5% | -6.5% | 8% | 11 |
| donchian_ens | +0.0% | -1.5 pp | -0.8% | -1.2% | 1% | 4 |

Last-7-day figures come from the same rules on the same prices; before the tracking start date they are a replay, not live results.

## Market trend

- Share of coins above their 50-day average: **5%**; above their 100-day average: **5%** (out of 20)
- Average 7-day move across coins: +1.4% (median +1.5%)
- BTC: 59,627 USD, 7-day -0.2%, below its 50-day and below its 100-day average

## Execution check (price seen vs close used)

- 245 signals noticed within 12 h of the close; median adverse move +0.17%, 46% worse than 0.30% (the paper account assumes 0.05% slippage plus fees)

## System health

- Runs in the last 7 days: 13 (expected 28 once running for a full week)
- Download failures in this run: 0; coins without the last closed day: 0

## Flags

- Only 13 runs in 7 days. Check the GitHub Actions tab.
