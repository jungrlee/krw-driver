# USD/KRW Driver Note — 2026-12-16

USD/KRW rose 2.47% to 1,356.3 on 16 Dec 2026. The driver model attributes Dollar bloc +0.15pp, Korean equities +0.07pp, Oil -0.00pp; +2.23pp is unexplained (KRW-specific flows or positioning). Largest single bucket: **Unexplained (KRW-specific)**.

## Key levels

| Level | Value |
|---|---|
| Last | 1,356.3 |
| 1-day change | +2.47% (z = +3.9 vs 60d vol) |
| 20d / 60d moving average | 1,329.8 / 1,337.2 |
| 1-month range | 1,311.7 – 1,356.3 |
| 3-month range | 1,311.7 – 1,384.9 |
| 20d realised vol (annualised) | 11.0% |

![USD/KRW](img/2026-12-16_price.png)

## Attribution

| Bucket | Last day | Last 20 days (cumulative) |
|---|---|---|
| Dollar bloc | +0.15pp | +1.44pp |
| Korean equities | +0.07pp | -0.00pp |
| Oil | -0.00pp | +0.04pp |
| Unexplained (KRW-specific) | +2.23pp | +0.23pp |
| **Actual USD/KRW move** | **+2.46%** | **+1.71%** |

![Attribution](img/2026-12-16_attribution.png)

## Current sensitivities

Rolling 120-day betas (point in time). Full-sample betas use Newey-West (HAC) t-stats.

| Driver | Rolling beta (now) | Full-sample beta | t-stat |
|---|---|---|---|
| US Dollar Index (% per 1%) | +0.578 | +0.512 | +12.7 |
| USD/CNH (offshore yuan) (% per 1%) | +0.915 | +0.416 | +7.0 |
| KOSPI index (% per 1%) | -0.038 | -0.060 | -7.1 |
| Brent crude (front month) (% per 1%) | -0.004 | -0.004 | -0.6 |

![Rolling betas](img/2026-12-16_betas.png)

## How reliable is this?

- Out-of-sample explained share of daily moves: **27%** (betas estimated through the previous day only; 2,001 days).
- In-sample R² for comparison: 29% — optimistic by construction.
- Sign of the move matched on **69%** of days.
- This is attribution, not a forecast: same-day drivers explain same-day moves.
- Timing: USD/KRW is matched with the previous New York session for DXY, US yields and oil, and with the same Seoul session for KOSPI. Close times still differ, so read 20-day totals with more confidence than single days.
