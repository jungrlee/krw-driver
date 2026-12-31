# USD/KRW Driver Note — 2026-12-30

USD/KRW fell 0.49% to 1,330.6 on 30 Dec 2026. The driver model attributes Dollar bloc +0.22pp, Korean equities +0.04pp, Oil +0.01pp; -0.76pp is unexplained (KRW-specific flows or positioning). Largest single bucket: **Unexplained (KRW-specific)**.

## Key levels

| Level | Value |
|---|---|
| Last | 1,330.6 |
| 1-day change | -0.49% (z = -0.9 vs 60d vol) |
| 20d / 60d moving average | 1,329.2 / 1,334.3 |
| 1-month range | 1,311.7 – 1,353.2 |
| 3-month range | 1,311.7 – 1,362.7 |
| 20d realised vol (annualised) | 9.1% |

![USD/KRW](img/2026-12-30_price.png)

## Attribution

| Bucket | Last day | Last 20 days (cumulative) |
|---|---|---|
| Dollar bloc | +0.22pp | +1.24pp |
| Korean equities | +0.04pp | +0.08pp |
| Oil | +0.01pp | -0.00pp |
| Unexplained (KRW-specific) | -0.76pp | -0.83pp |
| **Actual USD/KRW move** | **-0.49%** | **+0.50%** |

![Attribution](img/2026-12-30_attribution.png)

## Current sensitivities

Rolling 120-day betas (point in time). Full-sample betas use Newey-West (HAC) t-stats.

| Driver | Rolling beta (now) | Full-sample beta | t-stat |
|---|---|---|---|
| US Dollar Index (% per 1%) | +0.555 | +0.513 | +12.8 |
| USD/CNH (offshore yuan) (% per 1%) | +0.817 | +0.415 | +7.0 |
| KOSPI index (% per 1%) | -0.034 | -0.058 | -6.9 |
| Brent crude (front month) (% per 1%) | -0.005 | -0.004 | -0.7 |

![Rolling betas](img/2026-12-30_betas.png)

## How reliable is this?

- Out-of-sample explained share of daily moves: **27%** (betas estimated through the previous day only; 2,011 days).
- In-sample R² for comparison: 29% — optimistic by construction.
- Sign of the move matched on **69%** of days.
- This is attribution, not a forecast: same-day drivers explain same-day moves.
- Timing: USD/KRW is matched with the previous New York session for DXY, US yields and oil, and with the same Seoul session for KOSPI. Close times still differ, so read 20-day totals with more confidence than single days.
