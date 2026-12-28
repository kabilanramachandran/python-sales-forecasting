# Sales Forecasting — Trend, Seasonality & 6-Month Outlook

> Trend first, then the numbers behind it.

![Sales Forecasting — Trend, Seasonality & 6-Month Outlook dashboard](outputs/dashboard.png)

> Three years of monthly sales turned into a moving-average trend view and a 6-month forward projection for planning.

## Business problem
FP&A planning needs a defensible near-term outlook that separates trend from seasonal noise.

## Method & tools
- Python (Pandas, NumPy, Matplotlib): `sales_forecasting.ipynb`
- 3- and 6-month moving averages, trend-based 6-month projection, year-on-year comparison
- Dashboard visual above is generated from the notebook's own computed outputs

## Key results
| Metric | Result |
|---|---|
| Avg monthly sales 2022 | £122,102 |
| Avg monthly sales 2023 | £135,270 |
| Avg monthly sales 2024 | £158,719 |
| Forecast Jan 2025 | £171,040 |
| Forecast Jun 2025 | £175,078 |

## How to run
Open `sales_forecasting.ipynb` in Jupyter and run all cells. Original chart: `sales_forecast.png`.

## Skills shown
Time-series analysis · forecasting for FP&A · seasonality analysis · Python

## Honest limitations
Dataset is **sample/synthetic** (seeded trend + seasonality + noise). The projection is a simple trend method for demonstration — production forecasting should add prediction intervals and backtesting.

## Work with me

I help finance teams and founders with FP&A, dashboards, and automation — the same approach shown in this project, applied to your data.

**Portfolio & services:** https://kabilanramachandran.github.io/

*Kabilan Ramachandran — Finance, AI & Digital Solutions · MSc Business Analysis · CIMA in progress (Management Case Study level)*
