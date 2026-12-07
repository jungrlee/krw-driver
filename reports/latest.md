# USD/KRW Driver Note — 2026-12-04

USD/KRW fell 0.70% to 1,316.4 on 04 Dec 2026. The driver model attributes Dollar bloc +0.13pp, Korean equities +0.26pp, Oil +0.01pp; -1.09pp is unexplained (KRW-specific flows or positioning). Largest single bucket: **Unexplained (KRW-specific)**.

## Key levels

| Level | Value |
|---|---|
| Last | 1,316.4 |
| 1-day change | -0.70% (z = -1.1 vs 60d vol) |
| 20d / 60d moving average | 1,336.2 / 1,342.7 |
| 1-month range | 1,316.4 – 1,362.7 |
| 3-month range | 1,316.4 – 1,384.9 |
| 20d realised vol (annualised) | 7.7% |

![USD/KRW](img/2026-12-04_price.png)

## Attribution

| Bucket | Last day | Last 20 days (cumulative) |
|---|---|---|
| Dollar bloc | +0.13pp | +2.78pp |
| Korean equities | +0.26pp | +0.03pp |
| Oil | +0.01pp | +0.04pp |
| Unexplained (KRW-specific) | -1.09pp | -4.64pp |
| **Actual USD/KRW move** | **-0.70%** | **-1.78%** |

![Attribution](img/2026-12-04_attribution.png)

## Current sensitivities

Rolling 120-day betas (point in time). Full-sample betas use Newey-West (HAC) t-stats.

| Driver | Rolling beta (now) | Full-sample beta | t-stat |
|---|---|---|---|
| US Dollar Index (% per 1%) | +0.632 | +0.511 | +12.7 |
| USD/CNH (offshore yuan) (% per 1%) | -0.464 | +0.412 | +6.9 |
| KOSPI index (% per 1%) | -0.048 | -0.060 | -7.0 |
| Brent crude (front month) (% per 1%) | -0.003 | -0.004 | -0.6 |

![Rolling betas](img/2026-12-04_betas.png)

## How reliable is this?

- Out-of-sample explained share of daily moves: **27%** (betas estimated through the previous day only; 1,994 days).
- In-sample R² for comparison: 29% — optimistic by construction.
- Sign of the move matched on **69%** of days.
- This is attribution, not a forecast: same-day drivers explain same-day moves.
- Timing: USD/KRW is matched with the previous New York session for DXY, US yields and oil, and with the same Seoul session for KOSPI. Close times still differ, so read 20-day totals with more confidence than single days.
