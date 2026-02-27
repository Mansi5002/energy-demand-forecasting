# Energy Demand Forecasting

## Project Overview
This project performs time series analysis on hourly energy consumption data (PJME region).

The objective is to forecast future daily energy demand using ARIMA modeling.

## Steps Performed
- Data loading and datetime indexing
- Resampling hourly data to daily averages
- Seasonal decomposition (trend, seasonality, residual)
- Train-test split (last 30 days)
- ARIMA(1,1,1) forecasting
- Evaluation using RMSE

## Model Used
ARIMA(1,1,1)

## Conclusion
The model captures seasonal behavior and provides short-term forecasts useful for energy demand planning.
