# USD/KRW Driver Note — 2026-12-10

USD/KRW rose 0.30% to 1,321.2 on 10 Dec 2026. The driver model attributes Dollar bloc -0.04pp, Korean equities -0.07pp, Oil +0.00pp; +0.41pp is unexplained (KRW-specific flows or positioning). Largest single bucket: **Unexplained (KRW-specific)**.

## Key levels

| Level | Value |
|---|---|
| Last | 1,321.2 |
| 1-day change | +0.30% (z = +0.5 vs 60d vol) |
| 20d / 60d moving average | 1,330.3 / 1,339.9 |
| 1-month range | 1,311.7 – 1,344.3 |
| 3-month range | 1,311.7 – 1,384.9 |
| 20d realised vol (annualised) | 6.2% |

![USD/KRW](img/2026-12-10_price.png)

## Attribution

| Bucket | Last day | Last 20 days (cumulative) |
|---|---|---|
| Dollar bloc | -0.04pp | +1.79pp |
| Korean equities | -0.07pp | -0.03pp |
| Oil | +0.00pp | +0.01pp |
| Unexplained (KRW-specific) | +0.41pp | -3.32pp |
| **Actual USD/KRW move** | **+0.30%** | **-1.55%** |

![Attribution](img/2026-12-10_attribution.png)

## Current sensitivities

Rolling 120-day betas (point in time). Full-sample betas use Newey-West (HAC) t-stats.

| Driver | Rolling beta (now) | Full-sample beta | t-stat |
|---|---|---|---|
| US Dollar Index (% per 1%) | +0.573 | +0.511 | +12.7 |
| USD/CNH (offshore yuan) (% per 1%) | -0.164 | +0.412 | +6.9 |
| KOSPI index (% per 1%) | -0.040 | -0.060 | -7.0 |
| Brent crude (front month) (% per 1%) | -0.002 | -0.004 | -0.6 |

![Rolling betas](img/2026-12-10_betas.png)

## How reliable is this?

- Out-of-sample explained share of daily moves: **27%** (betas estimated through the previous day only; 1,998 days).
- In-sample R² for comparison: 29% — optimistic by construction.
- Sign of the move matched on **69%** of days.
- This is attribution, not a forecast: same-day drivers explain same-day moves.
- Timing: USD/KRW is matched with the previous New York session for DXY, US yields and oil, and with the same Seoul session for KOSPI. Close times still differ, so read 20-day totals with more confidence than single days.
