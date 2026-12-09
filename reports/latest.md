# USD/KRW Driver Note — 2026-12-09

USD/KRW rose 0.63% to 1,320.0 on 09 Dec 2026. The driver model attributes Dollar bloc +0.02pp, Korean equities +0.05pp, Oil -0.00pp; +0.56pp is unexplained (KRW-specific flows or positioning). Largest single bucket: **Unexplained (KRW-specific)**.

## Key levels

| Level | Value |
|---|---|
| Last | 1,320.0 |
| 1-day change | +0.63% (z = +1.1 vs 60d vol) |
| 20d / 60d moving average | 1,331.2 / 1,340.9 |
| 1-month range | 1,311.7 – 1,344.3 |
| 3-month range | 1,311.7 – 1,384.9 |
| 20d realised vol (annualised) | 6.4% |

![USD/KRW](img/2026-12-09_price.png)

## Attribution

| Bucket | Last day | Last 20 days (cumulative) |
|---|---|---|
| Dollar bloc | +0.02pp | +2.37pp |
| Korean equities | +0.05pp | -0.06pp |
| Oil | -0.00pp | +0.01pp |
| Unexplained (KRW-specific) | +0.56pp | -4.11pp |
| **Actual USD/KRW move** | **+0.63%** | **-1.79%** |

![Attribution](img/2026-12-09_attribution.png)

## Current sensitivities

Rolling 120-day betas (point in time). Full-sample betas use Newey-West (HAC) t-stats.

| Driver | Rolling beta (now) | Full-sample beta | t-stat |
|---|---|---|---|
| US Dollar Index (% per 1%) | +0.575 | +0.511 | +12.7 |
| USD/CNH (offshore yuan) (% per 1%) | -0.108 | +0.412 | +6.9 |
| KOSPI index (% per 1%) | -0.040 | -0.060 | -7.0 |
| Brent crude (front month) (% per 1%) | -0.001 | -0.004 | -0.6 |

![Rolling betas](img/2026-12-09_betas.png)

## How reliable is this?

- Out-of-sample explained share of daily moves: **27%** (betas estimated through the previous day only; 1,997 days).
- In-sample R² for comparison: 29% — optimistic by construction.
- Sign of the move matched on **69%** of days.
- This is attribution, not a forecast: same-day drivers explain same-day moves.
- Timing: USD/KRW is matched with the previous New York session for DXY, US yields and oil, and with the same Seoul session for KOSPI. Close times still differ, so read 20-day totals with more confidence than single days.
