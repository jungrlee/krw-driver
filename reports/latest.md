# USD/KRW Driver Note — 2026-12-16

USD/KRW rose 1.33% to 1,340.9 on 16 Dec 2026. The driver model attributes Dollar bloc -0.14pp, Korean equities -0.02pp, Oil +0.00pp; +1.48pp is unexplained (KRW-specific flows or positioning). Largest single bucket: **Unexplained (KRW-specific)**.

## Key levels

| Level | Value |
|---|---|
| Last | 1,340.9 |
| 1-day change | +1.33% (z = +2.3 vs 60d vol) |
| 20d / 60d moving average | 1,329.0 / 1,336.9 |
| 1-month range | 1,311.7 – 1,344.3 |
| 3-month range | 1,311.7 – 1,384.9 |
| 20d realised vol (annualised) | 8.1% |

![USD/KRW](img/2026-12-16_price.png)

## Attribution

| Bucket | Last day | Last 20 days (cumulative) |
|---|---|---|
| Dollar bloc | -0.14pp | +1.22pp |
| Korean equities | -0.02pp | -0.11pp |
| Oil | +0.00pp | +0.02pp |
| Unexplained (KRW-specific) | +1.48pp | -0.74pp |
| **Actual USD/KRW move** | **+1.33%** | **+0.39%** |

![Attribution](img/2026-12-16_attribution.png)

## Current sensitivities

Rolling 120-day betas (point in time). Full-sample betas use Newey-West (HAC) t-stats.

| Driver | Rolling beta (now) | Full-sample beta | t-stat |
|---|---|---|---|
| US Dollar Index (% per 1%) | +0.518 | +0.510 | +12.7 |
| USD/CNH (offshore yuan) (% per 1%) | +0.503 | +0.415 | +7.0 |
| KOSPI index (% per 1%) | -0.038 | -0.060 | -7.0 |
| Brent crude (front month) (% per 1%) | -0.004 | -0.004 | -0.7 |

![Rolling betas](img/2026-12-16_betas.png)

## How reliable is this?

- Out-of-sample explained share of daily moves: **26%** (betas estimated through the previous day only; 2,002 days).
- In-sample R² for comparison: 29% — optimistic by construction.
- Sign of the move matched on **69%** of days.
- This is attribution, not a forecast: same-day drivers explain same-day moves.
- Timing: USD/KRW is matched with the previous New York session for DXY, US yields and oil, and with the same Seoul session for KOSPI. Close times still differ, so read 20-day totals with more confidence than single days.
