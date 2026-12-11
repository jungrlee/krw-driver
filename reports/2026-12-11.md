# USD/KRW Driver Note — 2026-12-11

USD/KRW rose 0.49% to 1,323.6 on 11 Dec 2026. The driver model attributes Dollar bloc +0.57pp, Korean equities +0.22pp, Oil -0.00pp; -0.29pp is unexplained (KRW-specific flows or positioning). Largest single bucket: **Dollar bloc**.

## Key levels

| Level | Value |
|---|---|
| Last | 1,323.6 |
| 1-day change | +0.49% (z = +0.8 vs 60d vol) |
| 20d / 60d moving average | 1,329.6 / 1,338.9 |
| 1-month range | 1,311.7 – 1,344.3 |
| 3-month range | 1,311.7 – 1,384.9 |
| 20d realised vol (annualised) | 6.3% |

![USD/KRW](img/2026-12-11_price.png)

## Attribution

| Bucket | Last day | Last 20 days (cumulative) |
|---|---|---|
| Dollar bloc | +0.57pp | +1.77pp |
| Korean equities | +0.22pp | +0.17pp |
| Oil | -0.00pp | +0.01pp |
| Unexplained (KRW-specific) | -0.29pp | -2.90pp |
| **Actual USD/KRW move** | **+0.49%** | **-0.95%** |

![Attribution](img/2026-12-11_attribution.png)

## Current sensitivities

Rolling 120-day betas (point in time). Full-sample betas use Newey-West (HAC) t-stats.

| Driver | Rolling beta (now) | Full-sample beta | t-stat |
|---|---|---|---|
| US Dollar Index (% per 1%) | +0.563 | +0.511 | +12.7 |
| USD/CNH (offshore yuan) (% per 1%) | -0.116 | +0.413 | +6.9 |
| KOSPI index (% per 1%) | -0.039 | -0.060 | -7.0 |
| Brent crude (front month) (% per 1%) | -0.002 | -0.004 | -0.6 |

![Rolling betas](img/2026-12-11_betas.png)

## How reliable is this?

- Out-of-sample explained share of daily moves: **27%** (betas estimated through the previous day only; 1,999 days).
- In-sample R² for comparison: 29% — optimistic by construction.
- Sign of the move matched on **69%** of days.
- This is attribution, not a forecast: same-day drivers explain same-day moves.
- Timing: USD/KRW is matched with the previous New York session for DXY, US yields and oil, and with the same Seoul session for KOSPI. Close times still differ, so read 20-day totals with more confidence than single days.
