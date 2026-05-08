# Retail Sales Forecasting using Time Series & Machine Learning

## Project Overview
This project focuses on end-to-end retail sales forecasting using both statistical time-series models and machine learning approaches. The objective was to analyze historical sales behavior, identify seasonality and temporal patterns, and build forecasting models capable of predicting future sales accurately.

The project includes:
- Time-series exploratory data analysis
- Trend and seasonality detection
- Stationarity testing
- ARIMA and SARIMA forecasting
- Prophet forecasting with seasonal effects
- XGBoost and LightGBM forecasting using lag and rolling features
- Forecast evaluation using MAE, RMSE, and MAPE

---

## Dataset
Rossmann Store Sales Dataset

Features include:
- Sales
- Customers
- Promotions
- Holidays
- Store information
- Competition distance
- Seasonal information

---

## Project Workflow

### 1. Exploratory Time Series Analysis
- Daily sales trend analysis
- Weekly seasonality analysis
- Monthly and quarterly trend analysis
- Rolling mean and rolling standard deviation
- Seasonal decomposition

### 2. Stationarity Testing
- Augmented Dickey-Fuller (ADF) Test
- Autocorrelation Analysis
- Partial Autocorrelation Analysis

### 3. Statistical Forecasting Models
#### ARIMA
- AIC/BIC optimization
- Residual diagnostics
- Forecast evaluation

#### SARIMA
- Seasonal parameter tuning
- Weekly seasonality modeling
- Seasonal differencing
- Forecast improvement over ARIMA

### 4. Prophet Forecasting
- Weekly and yearly seasonality
- Holiday effects
- Business-oriented forecasting

### 5. Machine Learning Forecasting
#### Feature Engineering
- Lag features
- Rolling statistics
- Calendar features
- Promotion effects

#### Models
- XGBoost Regressor
- LightGBM Regressor

---

## Model Performance

| Model | MAPE |
|------|------|
| ARIMA | 19.37% |
| SARIMA | 17.19% |
| XGBoost | 7.39% |

---

## Key Insights
- Strong weekly seasonality was identified in retail sales.
- SARIMA significantly improved seasonal forecasting over ARIMA.
- Machine learning models outperformed statistical models by capturing nonlinear demand behavior and promotion effects.
- Lag and rolling features were critical for ML forecasting performance.

---

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Statsmodels
- Prophet
- XGBoost
- LightGBM
- Scikit-learn

---

## Forecasting Techniques Covered
- Time Series Analysis
- Stationarity Testing
- ACF/PACF Analysis
- ARIMA
- SARIMA
- Prophet
- Gradient Boosting Forecasting
- Feature Engineering for Time Series

---

## Business Impact
This forecasting pipeline can help retail businesses:
- Improve demand planning
- Optimize inventory management
- Reduce stockouts
- Improve promotional planning
- Support business decision-making

---

## Author
Umananth R | Data Scientist
