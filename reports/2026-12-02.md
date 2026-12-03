# USD/KRW Driver Note — 2026-12-02

USD/KRW rose 0.26% to 1,327.5 on 02 Dec 2026. The driver model attributes Dollar bloc +0.20pp, Korean equities -0.06pp, Oil +0.00pp; +0.12pp is unexplained (KRW-specific flows or positioning). Largest single bucket: **Dollar bloc**.

## Key levels

| Level | Value |
|---|---|
| Last | 1,327.5 |
| 1-day change | +0.26% (z = +0.4 vs 60d vol) |
| 20d / 60d moving average | 1,339.0 / 1,343.4 |
| 1-month range | 1,324.0 – 1,362.7 |
| 3-month range | 1,321.8 – 1,384.9 |
| 20d realised vol (annualised) | 8.8% |

![USD/KRW](img/2026-12-02_price.png)

## Attribution

| Bucket | Last day | Last 20 days (cumulative) |
|---|---|---|
| Dollar bloc | +0.20pp | +2.07pp |
| Korean equities | -0.06pp | +0.08pp |
| Oil | +0.00pp | -0.06pp |
| Unexplained (KRW-specific) | +0.12pp | -3.39pp |
| **Actual USD/KRW move** | **+0.26%** | **-1.30%** |

![Attribution](img/2026-12-02_attribution.png)

## Current sensitivities

Rolling 120-day betas (point in time). Full-sample betas use Newey-West (HAC) t-stats.

| Driver | Rolling beta (now) | Full-sample beta | t-stat |
|---|---|---|---|
| US Dollar Index (% per 1%) | +0.629 | +0.511 | +12.7 |
| USD/CNH (offshore yuan) (% per 1%) | -0.366 | +0.412 | +6.9 |
| KOSPI index (% per 1%) | -0.051 | -0.061 | -7.1 |
| Brent crude (front month) (% per 1%) | -0.004 | -0.004 | -0.7 |

![Rolling betas](img/2026-12-02_betas.png)

## How reliable is this?

- Out-of-sample explained share of daily moves: **27%** (betas estimated through the previous day only; 1,992 days).
- In-sample R² for comparison: 29% — optimistic by construction.
- Sign of the move matched on **69%** of days.
- This is attribution, not a forecast: same-day drivers explain same-day moves.
- Timing: USD/KRW is matched with the previous New York session for DXY, US yields and oil, and with the same Seoul session for KOSPI. Close times still differ, so read 20-day totals with more confidence than single days.
