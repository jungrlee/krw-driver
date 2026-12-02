# USD/KRW Driver Note — 2026-12-01

USD/KRW fell 0.56% to 1,324.0 on 01 Dec 2026. The driver model attributes Dollar bloc +0.24pp, Korean equities -0.06pp, Oil -0.00pp; -0.74pp is unexplained (KRW-specific flows or positioning). Largest single bucket: **Unexplained (KRW-specific)**.

## Key levels

| Level | Value |
|---|---|
| Last | 1,324.0 |
| 1-day change | -0.56% (z = -0.9 vs 60d vol) |
| 20d / 60d moving average | 1,339.7 / 1,343.6 |
| 1-month range | 1,324.0 – 1,362.7 |
| 3-month range | 1,321.8 – 1,384.9 |
| 20d realised vol (annualised) | 8.7% |

![USD/KRW](img/2026-12-01_price.png)

## Attribution

| Bucket | Last day | Last 20 days (cumulative) |
|---|---|---|
| Dollar bloc | +0.24pp | +1.85pp |
| Korean equities | -0.06pp | +0.24pp |
| Oil | -0.00pp | -0.37pp |
| Unexplained (KRW-specific) | -0.74pp | -1.84pp |
| **Actual USD/KRW move** | **-0.56%** | **-0.12%** |

![Attribution](img/2026-12-01_attribution.png)

## Current sensitivities

Rolling 120-day betas (point in time). Full-sample betas use Newey-West (HAC) t-stats.

| Driver | Rolling beta (now) | Full-sample beta | t-stat |
|---|---|---|---|
| US Dollar Index (% per 1%) | +0.628 | +0.511 | +12.7 |
| USD/CNH (offshore yuan) (% per 1%) | -0.373 | +0.412 | +6.9 |
| KOSPI index (% per 1%) | -0.051 | -0.061 | -7.1 |
| Brent crude (front month) (% per 1%) | -0.003 | -0.004 | -0.7 |

![Rolling betas](img/2026-12-01_betas.png)

## How reliable is this?

- Out-of-sample explained share of daily moves: **27%** (betas estimated through the previous day only; 1,991 days).
- In-sample R² for comparison: 29% — optimistic by construction.
- Sign of the move matched on **69%** of days.
- This is attribution, not a forecast: same-day drivers explain same-day moves.
- Timing: USD/KRW is matched with the previous New York session for DXY, US yields and oil, and with the same Seoul session for KOSPI. Close times still differ, so read 20-day totals with more confidence than single days.
