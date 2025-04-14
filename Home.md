# Deep Learning Model Comparison Project Wiki

## Time Series Forecasting Datasets

This project focuses on comparing various deep learning models and baseline approaches for time series forecasting across five distinct domains. All datasets follow a fixed 70% training/30% testing split ratio. The validation set partitioning will be determined based on specific experimental requirements.

### 1. Finance Time Series Dataset

**Data Source:** Bloomberg Terminal, Yahoo Finance API, CRSP Database

**Data Type:** Univariate and multivariate time series

**Dataset Content:** Financial market data including daily stock prices, trading volumes, market indices (S&P 500, NASDAQ, FTSE, Nikkei), forex rates, and commodity prices with corresponding technical indicators.

**Time Span and Frequency:** January 2010 to December 2023, daily data (trading days)

**Prediction Time Horizon:** 1-day, 5-day, and 20-day ahead forecasts of closing prices and volatility

**Partition Method:**
- Training set: 2010-01-01 to 2020-12-31 (approximately 70%)
- Test set: 2021-01-01 to 2023-12-31 (approximately 30%)
- Validation set: To be determined

### 2. Retail Time Series Dataset

**Data Source:** Walmart Retail Dataset (from M5 Forecast Accuracy Contest)

**Data Type:** Hierarchical Multivariate Time Series

**Data Set Content:** Daily sales volume, price information, promotions, special events, and holiday markers for 3 states (CA, TX, WI), 10 stores, 3 product categories (Food, Household Goods, Hobby Goods), and 7 departments totaling 30,490 products.

**Time Horizon and Frequency:** daily sales data from January 29, 2011 to June 19, 2016 (~5.5 years)

**Forecast Timeframe:** 28-day rolling forecast window

**Partition Method:**
- Training Set: 2011-01-29 to 2016-04-24 (~1,913 days, 88% of data)
- Validation Set: 2016-04-25 to 2016-05-22 (28 days, ~1.3% of data)
- Test Set: 2016-05-23 to 2016-06-19 (28 days, ~1.3% data)

### 3. Climate Time Series Dataset

**Data Source:** NOAA Climate Data, European Centre for Medium-Range Weather Forecasts (ECMWF)

**Data Type:** Multivariate time series

**Dataset Content:** Temperature, humidity, atmospheric pressure, wind speed, precipitation, solar radiation, and derived weather indices from multiple global monitoring stations.

**Time Span and Frequency:** January 2000 to December 2023, hourly data aggregated to daily

**Prediction Time Horizon:** 1-day, 7-day, and 14-day ahead forecasts of temperature and precipitation

**Partition Method:**
- Training set: 2000-01-01 to 2016-12-31 (approximately 70%)
- Test set: 2017-01-01 to 2023-12-31 (approximately 30%)
- Validation set: To be determined

### 4. Energy Time Series Dataset

**Data Source:** PJM Interconnection, EIA Open Data, ENTSO-E Transparency Platform

**Data Type:** Multivariate time series

**Dataset Content:** Hourly electricity load, power generation by source (renewables, thermal, nuclear), grid frequency, electricity prices, with corresponding weather features and calendar indicators.

**Time Span and Frequency:** January 2015 to December 2023, hourly data

**Prediction Time Horizon:** 24-hour, 48-hour, and 168-hour (1-week) ahead electricity load and price forecasts

**Partition Method:**
- Training set: 2015-01-01 to 2021-06-30 (approximately 70%)
- Test set: 2021-07-01 to 2023-12-31 (approximately 30%)
- Validation set: To be determined

### 5. Transportation Time Series Dataset

**Data Source:** NYC Taxi & Limousine Commission, Uber Movement, Transportation Research Board

**Data Type:** Multivariate time series with spatial components

**Dataset Content:** Hourly traffic flow, travel times, ridership volumes, average speeds on key routes, with corresponding weather conditions and event indicators.

**Time Span and Frequency:** January 2017 to December 2023, hourly data

**Prediction Time Horizon:** 1-hour, 6-hour, and 24-hour ahead traffic flow and travel time forecasts

**Partition Method:**
- Training set: 2017-01-01 to 2021-09-30 (approximately 70%)
- Test set: 2021-10-01 to 2023-12-31 (approximately 30%)
- Validation set: To be determined

## Time Series Preprocessing Pipeline

All time series datasets will undergo the following specialized preprocessing steps:

1. Missing value handling: Forward-fill, interpolation, or specialized time series imputation methods
2. Outlier detection and treatment: Based on IQR, Z-score, or time series decomposition methods
3. Feature scaling: Min-Max or Z-score normalization with careful handling of temporal dependencies
4. Temporal feature extraction: 
   - Calendar features: year, month, day, weekday, hour, holiday indicators
   - Cyclical encoding of time features using sine/cosine transformations
   - Lag features of target variables (t-1, t-2, t-7, t-30, etc.)
   - Rolling statistics (mean, std, min, max) over various windows
5. Stationarity transformations: Differencing, log transformations, or other techniques as appropriate
6. Data resampling: Ensuring consistent frequency across all time points
7. Sequence preparation: Creating sliding windows of appropriate lengths for sequence-based models

## Model Architecture Types

The project will compare the following types of models for time series forecasting:

1. **Baseline Models:**
   - Statistical methods (ARIMA, ETS, SARIMA)
   - Classical machine learning (Random Forest, XGBoost with time features)

2. **Deep Learning Models:**
   - Recurrent Neural Networks (LSTM, GRU)
   - Temporal Convolutional Networks (TCN)
   - Transformer-based models (Transformer, Informer)
   - Hybrid models (CNN-LSTM, CNN-GRU)
   - State-of-the-art architectures (N-BEATS, DeepAR, TFT)

## Time Series Evaluation Metrics

The following time series specific evaluation metrics will be employed:

- **Error Metrics:** 
  - Mean Absolute Error (MAE)
  - Root Mean Square Error (RMSE)
  - Mean Absolute Percentage Error (MAPE)
  - Symmetric Mean Absolute Percentage Error (SMAPE)
- **Scale-free Metrics:**
  - Mean Absolute Scaled Error (MASE)
  - R² and Adjusted R²
- **Domain-specific Metrics:** 
  - Directional accuracy (for financial forecasting)
  - Peak prediction error (for energy and transportation)
  - Weighted RMSE with higher penalties for specific conditions

Note: We will perform statistical significance tests (Diebold-Mariano test) to verify whether performance differences between models are statistically significant.