🔌 Energy Consumption Time Series Forecasting
📌 Project Overview

This project focuses on short-term forecasting of household energy consumption using historical time-series data. Multiple forecasting approaches are implemented and compared to understand how statistical, decompositional, and machine learning models perform on temporal energy usage patterns.

🎯 Objective

Forecast hourly household energy consumption

Capture time-based patterns such as daily and weekly seasonality

Compare performance of:

ARIMA

Prophet

XGBoost

Evaluate models using MAE and RMSE

Visualize actual vs predicted energy usage

📊 Dataset

Household Power Consumption Dataset
Source: UCI Machine Learning Repository

Real-world household electricity usage data

Recorded at 1-minute intervals

Publicly available online dataset

Key Variable Used

Global_active_power (kilowatts) – target variable

Dataset Access

The dataset is automatically downloaded from the UCI repository within the notebook/script to ensure reproducibility.

🧠 Methodology
1️⃣ Data Loading & Parsing

Dataset downloaded programmatically from UCI

Date and Time columns combined into a single datetime index

Missing values handled appropriately

2️⃣ Time Series Resampling

Original minute-level data resampled to hourly averages

Reduces noise and improves forecasting stability

3️⃣ Feature Engineering (for ML Model)

Hour of day

Day of week

Weekend indicator

Lag features (previous hour, previous day)

4️⃣ Model Training
Model	Description
ARIMA	Classical statistical time series model
Prophet	Trend + seasonality-based forecasting
XGBoost	Machine learning regression with engineered features
5️⃣ Model Evaluation

Mean Absolute Error (MAE)

Root Mean Squared Error (RMSE)

📈 Visualization

Line plots comparing:

Actual energy usage

Forecasted values from each model

Helps visually assess forecasting accuracy and trend capture

🧪 Technologies Used

Python

Pandas, NumPy

Matplotlib, Seaborn

Statsmodels (ARIMA)

Prophet

XGBoost

Scikit-learn

📊 Results Summary

XGBoost achieved the best overall accuracy due to feature engineering and nonlinear learning capability

Prophet effectively captured daily and weekly seasonality

ARIMA performed well for short-term linear trends but struggled with complex patterns
