# Retail Sales Forecasting

Forecasts 90 days of daily sales with Prophet.

**Data:** synthetic. Two years (2023-2024) generated with an upward trend, a weekend increase, a November-December increase and random noise.

## Results on the held-out last 90 days
| Model | MAE | MAPE |
|---|---|---|
| Prophet | 209.3 | 12.5% |
| Baseline (repeat last week) | 266.3 | 16.0% |

Prophet beats the baseline, but the error is much larger than the 50-point random noise in the data. The test period includes the November-December jump, and the model had less than two full years to learn it.

## Run
```
pip install -r requirements.txt
jupyter notebook Sales_Forecasting.ipynb
```
The notebook writes `PowerBI_Source_Data.csv` for the dashboard.
