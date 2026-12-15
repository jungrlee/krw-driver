# USD/KRW Driver Note — 2026-12-14

USD/KRW fell 0.20% to 1,323.3 on 14 Dec 2026. The driver model attributes Dollar bloc -0.09pp, Korean equities -0.05pp, Oil +0.01pp; -0.07pp is unexplained (KRW-specific flows or positioning). Largest single bucket: **Dollar bloc**.

## Key levels

| Level | Value |
|---|---|
| Last | 1,323.3 |
| 1-day change | -0.20% (z = -0.3 vs 60d vol) |
| 20d / 60d moving average | 1,329.2 / 1,337.9 |
| 1-month range | 1,311.7 – 1,344.3 |
| 3-month range | 1,311.7 – 1,384.9 |
| 20d realised vol (annualised) | 6.6% |

![USD/KRW](img/2026-12-14_price.png)

## Attribution

| Bucket | Last day | Last 20 days (cumulative) |
|---|---|---|
| Dollar bloc | -0.09pp | +1.46pp |
| Korean equities | -0.05pp | +0.07pp |
| Oil | +0.01pp | +0.04pp |
| Unexplained (KRW-specific) | -0.07pp | -2.37pp |
| **Actual USD/KRW move** | **-0.20%** | **-0.79%** |

![Attribution](img/2026-12-14_attribution.png)

## Current sensitivities

Rolling 120-day betas (point in time). Full-sample betas use Newey-West (HAC) t-stats.

| Driver | Rolling beta (now) | Full-sample beta | t-stat |
|---|---|---|---|
| US Dollar Index (% per 1%) | +0.576 | +0.511 | +12.7 |
| USD/CNH (offshore yuan) (% per 1%) | -0.144 | +0.412 | +6.9 |
| KOSPI index (% per 1%) | -0.039 | -0.060 | -7.0 |
| Brent crude (front month) (% per 1%) | -0.003 | -0.004 | -0.6 |

![Rolling betas](img/2026-12-14_betas.png)

## How reliable is this?

- Out-of-sample explained share of daily moves: **27%** (betas estimated through the previous day only; 2,000 days).
- In-sample R² for comparison: 29% — optimistic by construction.
- Sign of the move matched on **69%** of days.
- This is attribution, not a forecast: same-day drivers explain same-day moves.
- Timing: USD/KRW is matched with the previous New York session for DXY, US yields and oil, and with the same Seoul session for KOSPI. Close times still differ, so read 20-day totals with more confidence than single days.
