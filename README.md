# Forecasting CPI and Market Volatility

## Objective
I examined time series forecasting methods for U.S. CPI and modeled the persistence of volatility in financial markets.

## Methodology
- Analyzed U.S. CPI data from FRED (CPIAUCNS) from 2000 to June 2026.
- Corrected the interpretation of the ADF test and applied differencing to address non-stationarity.
- Removed initialization residuals to improve the reliability of the Ljung-Box test.
- Applied SARIMA to capture annual seasonal patterns in CPI.
- Fitted a GARCH(1,1) model to daily S&P 500 returns from 2000 to 2024.
- Calculated volatility persistence, shock half-life, and long-run volatility.
- Used expanding-window backtesting to compare seasonal naive, ARIMA, and SARIMA forecasts across eleven forecast origins.
- Implemented and tested the `forecast_evaluation.py` module.

## Key Findings
- The original ARIMA model incorrectly interpreted the ADF test, included misleading initial residuals, and ignored annual seasonality.
- The corrected SARIMA model captured seasonal CPI patterns, but Ljung-Box p-values of 0.0144 and 0.0183 indicated that residual autocorrelation remained.
- The GARCH model showed volatility persistence of 0.9826, with a shock half-life of 39.5 trading days and long-run volatility of 1.1628%.
- The expanding-window backtest produced mean MASE values of 1.6324 for seasonal naive, 0.6178 for ARIMA, and 0.4719 for SARIMA.
- SARIMA achieved the lowest average forecast error, although its performance varied across forecast periods.
- The backtesting function passed all automated checks. However, model orders were selected using the full dataset, so the evaluation was not fully out of sample.

I found that accounting for seasonality improves CPI forecasting and that evaluating models across multiple periods provides a more reliable comparison than relying on a single forecast.
