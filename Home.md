# Deep Learning Model Comparison Project Wiki

## Dataset Description

This project utilizes five distinct datasets across different domains for model training and testing. All datasets follow a fixed 70% training/30% testing split ratio. The validation set partitioning will be determined based on specific experimental requirements.

### 1. Finance Dataset

**Data Source:** Bloomberg Terminal, Yahoo Finance API, CRSP Database

**Data Type:** Time series, structured data

**Dataset Content:** Stock market data including price information (open, high, low, close), trading volume, market capitalization, P/E ratios, dividend yields, and various technical indicators (e.g., MA, MACD, RSI) for major indices and individual stocks.

**Time Span and Frequency:** January 2010 to December 2023, daily data

**Prediction Time Horizon:** 1-day, 5-day, and 20-day future price movements and volatility

**Partition Method:**
- Training set: 2010-01-01 to 2020-12-31 (approximately 70%)
- Test set: 2021-01-01 to 2023-12-31 (approximately 30%)
- Validation set: To be determined

### 2. Retail Dataset

**Data Source:** Internal retail database, public e-commerce datasets (Amazon reviews, Instacart)

**Data Type:** Time series + categorical data

**Dataset Content:** Product categories, pricing information, sales volumes, promotional events, customer demographics, review counts, ratings, seasonal features, and inventory levels.

**Time Span and Frequency:** January 2016 to December 2023, daily data

**Prediction Time Horizon:** 7-day and 30-day sales volume forecasts

**Partition Method:**
- Training set: 2016-01-01 to 2021-04-30 (approximately 70%)
- Test set: 2021-05-01 to 2023-12-31 (approximately 30%)
- Validation set: To be determined

### 3. Climate Dataset

**Data Source:** NOAA Climate Data, European Centre for Medium-Range Weather Forecasts (ECMWF), WorldClim

**Data Type:** Time series, multivariate spatial-temporal data

**Dataset Content:** Temperature, humidity, atmospheric pressure, wind speed, wind direction, precipitation, solar radiation, soil moisture, and derived climate indices.

**Time Span and Frequency:** January 2000 to December 2023, hourly and daily data

**Prediction Time Horizon:** 24-hour, 7-day, and seasonal climate variable forecasts

**Partition Method:**
- Training set: 2000-01-01 to 2016-12-31 (approximately 70%)
- Test set: 2017-01-01 to 2023-12-31 (approximately 30%)
- Validation set: To be determined

### 4. Energy Dataset

**Data Source:** PJM Interconnection, EIA Open Data, ENTSO-E Transparency Platform

**Data Type:** Time series, numerical data

**Dataset Content:** Regional electricity load, power generation by source (renewables, thermal, nuclear), grid frequency, electricity prices, temperature, humidity, day type indicators (workday/holiday).

**Time Span and Frequency:** January 2015 to December 2023, hourly data

**Prediction Time Horizon:** 24-hour and 7-day electricity load and price forecasts

**Partition Method:**
- Training set: 2015-01-01 to 2021-06-30 (approximately 70%)
- Test set: 2021-07-01 to 2023-12-31 (approximately 30%)
- Validation set: To be determined

### 5. Transportation Dataset

**Data Source:** NYC Taxi & Limousine Commission, Uber Movement, Transportation Research Board

**Data Type:** Time series + spatial data

**Dataset Content:** Traffic flow, travel times, vehicle counts, origin-destination matrices, trip duration, distance, fare information, weather conditions, and special event indicators.

**Time Span and Frequency:** January 2017 to December 2023, hourly and daily data

**Prediction Time Horizon:** 1-hour, 24-hour, and rush hour traffic conditions and demand forecasts

**Partition Method:**
- Training set: 2017-01-01 to 2021-09-30 (approximately 70%)
- Test set: 2021-10-01 to 2023-12-31 (approximately 30%)
- Validation set: To be determined

## Data Preprocessing Pipeline

All datasets will undergo the following general preprocessing steps:

1. Missing value handling: Forward-fill, mean imputation, or model-based imputation depending on data characteristics
2. Outlier detection and treatment: Based on IQR or Z-score methods
3. Feature scaling: Min-Max or Z-score normalization based on model requirements
4. Temporal feature extraction: Deriving year, month, day, weekday, hour features from timestamps
5. Feature engineering: Domain-specific derived features for each dataset
6. Data resampling: Handling consistency across different frequency data
7. Dimensionality reduction: Where applicable for high-dimensional features

## Model Evaluation Metrics

The following evaluation metrics will be employed based on prediction task types:

- Regression tasks: RMSE, MAE, MAPE, R²
- Classification tasks: Accuracy, Precision, Recall, F1-score, AUC-ROC
- Time series forecasting: RMSE, MAE, Directional accuracy
- Probabilistic forecasting: Log-likelihood, Brier score

Note: Final evaluation will combine multiple metrics to comprehensively assess model performance. Statistical significance tests will be conducted to verify whether performance differences are significant.