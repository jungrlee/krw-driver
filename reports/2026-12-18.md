# USD/KRW Driver Note — 2026-12-18

USD/KRW fell 1.07% to 1,338.8 on 18 Dec 2026. The driver model attributes Dollar bloc -0.33pp, Korean equities +0.00pp, Oil -0.01pp; -0.73pp is unexplained (KRW-specific flows or positioning). Largest single bucket: **Unexplained (KRW-specific)**.

## Key levels

| Level | Value |
|---|---|
| Last | 1,338.8 |
| 1-day change | -1.07% (z = -1.8 vs 60d vol) |
| 20d / 60d moving average | 1,330.3 / 1,336.3 |
| 1-month range | 1,311.7 – 1,353.2 |
| 3-month range | 1,311.7 – 1,367.4 |
| 20d realised vol (annualised) | 9.5% |

![USD/KRW](img/2026-12-18_price.png)

## Attribution

| Bucket | Last day | Last 20 days (cumulative) |
|---|---|---|
| Dollar bloc | -0.33pp | +1.21pp |
| Korean equities | +0.00pp | -0.05pp |
| Oil | -0.01pp | -0.01pp |
| Unexplained (KRW-specific) | -0.73pp | -0.51pp |
| **Actual USD/KRW move** | **-1.07%** | **+0.63%** |

![Attribution](img/2026-12-18_attribution.png)

## Current sensitivities

Rolling 120-day betas (point in time). Full-sample betas use Newey-West (HAC) t-stats.

| Driver | Rolling beta (now) | Full-sample beta | t-stat |
|---|---|---|---|
| US Dollar Index (% per 1%) | +0.541 | +0.512 | +12.7 |
| USD/CNH (offshore yuan) (% per 1%) | +0.617 | +0.415 | +7.0 |
| KOSPI index (% per 1%) | -0.037 | -0.059 | -7.0 |
| Brent crude (front month) (% per 1%) | -0.005 | -0.004 | -0.7 |

![Rolling betas](img/2026-12-18_betas.png)

## How reliable is this?

- Out-of-sample explained share of daily moves: **27%** (betas estimated through the previous day only; 2,004 days).
- In-sample R² for comparison: 29% — optimistic by construction.
- Sign of the move matched on **69%** of days.
- This is attribution, not a forecast: same-day drivers explain same-day moves.
- Timing: USD/KRW is matched with the previous New York session for DXY, US yields and oil, and with the same Seoul session for KOSPI. Close times still differ, so read 20-day totals with more confidence than single days.
