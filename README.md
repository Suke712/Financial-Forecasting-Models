# Market Prediction Lab 📈

A collection of quantitative analysis notebooks exploring different approaches to financial forecasting, from classical statistics to modern machine learning. This project compares how different models handle the volatility of Stocks (AAPL) and Crypto (BTC).

## 📂 Project Structure

### 1. `time_series_analysis.ipynb` (Statistical Approach)
**Goal:** Rigorous forecasting of stock prices using **ARIMA**.
*   **Method:** AutoRegressive Integrated Moving Average.
*   **Key Techniques:** 
    *   **Stationarity Checks**: Augmented Dickey-Fuller (ADF) test.
    *   **Differencing**: Removal of trends to stabilize the mean.
    *   **Evaluation**: Walk-Forward Validation (Rolling Forecast) to ensure realistic test metrics (avoiding the "flat line" error).

### 2. `analysis.ipynb` (Baseline Machine Learning)
**Goal:** Establishing a baseline prediction model using **Linear Regression**.
*   **Method:** Simple OLS Regression.
*   **Feature Engineering:** Construction of 10-day and 50-day Moving Averages (SMA).
*   **Purpose:** To demonstrate the fundamental workflow of data fetching, train/test splitting, and feature creation without the complexity of deep learning.

### 3. `crypto_xgboost.ipynb` (Advanced Machine Learning)
**Goal:** Capturing Bitcoin's volatility using **Gradient Boosting**.
*   **Method:** XGBoost Regressor.
*   **Advanced Features:** 
    *   **RSI** (Relative Strength Index) for momentum.
    *   **MACD** (Moving Average Convergence Divergence) for trend following.
    *   **Bollinger Bands** for volatility breakouts.
*   **Validation Strategy:** One-Step-Ahead Walk-Forward Validation to prevent error accumulation (drift) and simulate a daily trading strategy.

## 🛠️ Dependencies

To run these notebooks, you will need the following Python libraries:

```bash
pip install pandas numpy matplotlib seaborn yfinance scikit-learn statsmodels xgboost
```

## 🚀 Usage

1.  Clone the repository:
    ```bash
    git clone https://github.com/yourusername/market-prediction-lab.git
    ```
2.  Install requirements.
3.  Run the notebooks in order of complexity:
    *   Start with `analysis.ipynb` for the basics.
    *   Move to `time_series_analysis.ipynb` for statistical depth.
    *   Finish with `crypto_xgboost.ipynb` for an applied algorithmic trading approach.

---
*Disclaimer: This project is for educational and research purposes only. Financial markets are unpredictable, and these models should not be used as financial advice.*
