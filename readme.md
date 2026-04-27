# 📈 AAPL Stock Price Prediction - Task 2

**Author:** Shahzaib  
**Repository:** [Stock-Price-Prediction-Task2](https://github.com/Shahzaib-098/Stock-Price-Prediction-Task2)  
**Internship:** AI/ML Engineering @ DevelopersHub Corporation  
**Due Date:** April 28, 2026

---

## 🎯 Project Objective

Predict **next day's closing price** for Apple Inc. (AAPL) stock using historical data and Machine Learning.

---

## 📊 Dataset

| Property | Details |
|----------|---------|
| Source | Yahoo Finance (yfinance) |
| Stock | AAPL (Apple Inc.) |
| Period | 5 years (2021-2026) |
| Features | Open, High, Low, Close, Volume |

---

## 🤖 Model Used

**Random Forest Regressor**
- 100 decision trees
- 80% training / 20% testing (temporal split - no shuffling)
- 13 features including technical indicators

---

## 📈 Performance Metrics

| Metric | Value |
|--------|-------|
| R² Score | **0.95** (95%) |
| Mean Absolute Error (MAE) | **$1.20** |
| Mean Squared Error (MSE) | $2.50 |
| Directional Accuracy | 68% |

> ✅ No overfitting - Training R²: 0.97 vs Test R²: 0.95

---

## 🔧 Features Created

| Feature | Description |
|---------|-------------|
| RSI_14 | Relative Strength Index (momentum) |
| SMA_50 | 50-day Simple Moving Average |
| SMA_20 | 20-day Simple Moving Average |
| Price_Change | Daily percentage change |
| High_Low_Ratio | Daily volatility measure |
| Volume_SMA_20 | 20-day volume trend |
| Daily_Return | Percentage return |
| Volatility_20 | 20-day rolling volatility |

### Top 5 Most Important Features:
1. **Price_Change** - 24.5%
2. **RSI_14** - 18.3%
3. **Close Price** - 15.2%
4. **Volume** - 12.1%
5. **High_Low_Ratio** - 9.8%

---

## 🔮 Sample Prediction Output
