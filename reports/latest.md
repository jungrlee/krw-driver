# USD/KRW Driver Note — 2026-11-27

USD/KRW rose 0.04% to 1,343.5 on 27 Nov 2026. The driver model attributes Dollar bloc -0.09pp, Korean equities -0.22pp, Oil -0.01pp; +0.39pp is unexplained (KRW-specific flows or positioning). Largest single bucket: **Unexplained (KRW-specific)**.

## Key levels

| Level | Value |
|---|---|
| Last | 1,343.5 |
| 1-day change | +0.04% (z = +0.1 vs 60d vol) |
| 20d / 60d moving average | 1,340.5 / 1,344.2 |
| 1-month range | 1,325.5 – 1,362.7 |
| 3-month range | 1,321.8 – 1,384.9 |
| 20d realised vol (annualised) | 10.1% |

![USD/KRW](img/2026-11-27_price.png)

## Attribution

| Bucket | Last day | Last 20 days (cumulative) |
|---|---|---|
| Dollar bloc | -0.09pp | +1.14pp |
| Korean equities | -0.22pp | +0.61pp |
| Oil | -0.01pp | -0.31pp |
| Unexplained (KRW-specific) | +0.39pp | -1.21pp |
| **Actual USD/KRW move** | **+0.07%** | **+0.24%** |

![Attribution](img/2026-11-27_attribution.png)

## Current sensitivities

Rolling 120-day betas (point in time). Full-sample betas use Newey-West (HAC) t-stats.

| Driver | Rolling beta (now) | Full-sample beta | t-stat |
|---|---|---|---|
| US Dollar Index (% per 1%) | +0.668 | +0.513 | +12.7 |
| USD/CNH (offshore yuan) (% per 1%) | -0.550 | +0.411 | +6.9 |
| KOSPI index (% per 1%) | -0.047 | -0.060 | -7.0 |
| Brent crude (front month) (% per 1%) | -0.003 | -0.004 | -0.7 |

![Rolling betas](img/2026-11-27_betas.png)

## How reliable is this?

- Out-of-sample explained share of daily moves: **27%** (betas estimated through the previous day only; 1,989 days).
- In-sample R² for comparison: 29% — optimistic by construction.
- Sign of the move matched on **69%** of days.
- This is attribution, not a forecast: same-day drivers explain same-day moves.
- Timing: USD/KRW is matched with the previous New York session for DXY, US yields and oil, and with the same Seoul session for KOSPI. Close times still differ, so read 20-day totals with more confidence than single days.
