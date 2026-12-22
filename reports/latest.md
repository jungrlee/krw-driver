# USD/KRW Driver Note — 2026-12-21

USD/KRW rose 0.27% to 1,342.4 on 21 Dec 2026. The driver model attributes Dollar bloc +0.12pp, Korean equities -0.10pp, Oil -0.00pp; +0.25pp is unexplained (KRW-specific flows or positioning). Largest single bucket: **Unexplained (KRW-specific)**.

## Key levels

| Level | Value |
|---|---|
| Last | 1,342.4 |
| 1-day change | +0.27% (z = +0.5 vs 60d vol) |
| 20d / 60d moving average | 1,330.2 / 1,336.1 |
| 1-month range | 1,311.7 – 1,353.2 |
| 3-month range | 1,311.7 – 1,367.4 |
| 20d realised vol (annualised) | 9.2% |

![USD/KRW](img/2026-12-21_price.png)

## Attribution

| Bucket | Last day | Last 20 days (cumulative) |
|---|---|---|
| Dollar bloc | +0.12pp | +1.29pp |
| Korean equities | -0.10pp | -0.38pp |
| Oil | -0.00pp | -0.01pp |
| Unexplained (KRW-specific) | +0.25pp | -0.32pp |
| **Actual USD/KRW move** | **+0.27%** | **+0.57%** |

![Attribution](img/2026-12-21_attribution.png)

## Current sensitivities

Rolling 120-day betas (point in time). Full-sample betas use Newey-West (HAC) t-stats.

| Driver | Rolling beta (now) | Full-sample beta | t-stat |
|---|---|---|---|
| US Dollar Index (% per 1%) | +0.548 | +0.512 | +12.8 |
| USD/CNH (offshore yuan) (% per 1%) | +0.613 | +0.415 | +7.0 |
| KOSPI index (% per 1%) | -0.036 | -0.059 | -6.9 |
| Brent crude (front month) (% per 1%) | -0.005 | -0.004 | -0.7 |

![Rolling betas](img/2026-12-21_betas.png)

## How reliable is this?

- Out-of-sample explained share of daily moves: **27%** (betas estimated through the previous day only; 2,005 days).
- In-sample R² for comparison: 29% — optimistic by construction.
- Sign of the move matched on **69%** of days.
- This is attribution, not a forecast: same-day drivers explain same-day moves.
- Timing: USD/KRW is matched with the previous New York session for DXY, US yields and oil, and with the same Seoul session for KOSPI. Close times still differ, so read 20-day totals with more confidence than single days.
