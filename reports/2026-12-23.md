# USD/KRW Driver Note — 2026-12-23

USD/KRW rose 0.36% to 1,336.3 on 23 Dec 2026. The driver model attributes Dollar bloc -0.03pp, Korean equities -0.03pp, Oil -0.02pp; +0.44pp is unexplained (KRW-specific flows or positioning). Largest single bucket: **Unexplained (KRW-specific)**.

## Key levels

| Level | Value |
|---|---|
| Last | 1,336.3 |
| 1-day change | +0.36% (z = +0.6 vs 60d vol) |
| 20d / 60d moving average | 1,329.4 / 1,335.4 |
| 1-month range | 1,311.7 – 1,353.2 |
| 3-month range | 1,311.7 – 1,362.7 |
| 20d realised vol (annualised) | 9.7% |

![USD/KRW](img/2026-12-23_price.png)

## Attribution

| Bucket | Last day | Last 20 days (cumulative) |
|---|---|---|
| Dollar bloc | -0.03pp | +0.90pp |
| Korean equities | -0.03pp | -0.21pp |
| Oil | -0.02pp | -0.05pp |
| Unexplained (KRW-specific) | +0.44pp | -1.00pp |
| **Actual USD/KRW move** | **+0.36%** | **-0.35%** |

![Attribution](img/2026-12-23_attribution.png)

## Current sensitivities

Rolling 120-day betas (point in time). Full-sample betas use Newey-West (HAC) t-stats.

| Driver | Rolling beta (now) | Full-sample beta | t-stat |
|---|---|---|---|
| US Dollar Index (% per 1%) | +0.548 | +0.513 | +12.8 |
| USD/CNH (offshore yuan) (% per 1%) | +0.673 | +0.415 | +7.0 |
| KOSPI index (% per 1%) | -0.036 | -0.059 | -6.9 |
| Brent crude (front month) (% per 1%) | -0.001 | -0.004 | -0.7 |

![Rolling betas](img/2026-12-23_betas.png)

## How reliable is this?

- Out-of-sample explained share of daily moves: **27%** (betas estimated through the previous day only; 2,007 days).
- In-sample R² for comparison: 29% — optimistic by construction.
- Sign of the move matched on **69%** of days.
- This is attribution, not a forecast: same-day drivers explain same-day moves.
- Timing: USD/KRW is matched with the previous New York session for DXY, US yields and oil, and with the same Seoul session for KOSPI. Close times still differ, so read 20-day totals with more confidence than single days.
