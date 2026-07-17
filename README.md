# Portfolio Optimization Model

Finance capstone project that builds an optimal investment portfolio using Python, based on Modern Portfolio Theory (Markowitz Optimization).

## 📌 Project Overview
This project analyzes historical stock data to calculate risk-return metrics and determine the optimal asset allocation that maximizes the Sharpe Ratio (best risk-adjusted return).

## 🛠️ Tools & Libraries
- Python
- Pandas, NumPy
- SciPy (Optimization)
- Matplotlib
- yFinance (Data source)

## 📊 Steps Performed
1. Collected historical price data for 5 stocks (AAPL, MSFT, GOOGL, AMZN, TSLA)
2. Calculated daily and annualized returns
3. Built covariance matrix to measure asset risk relationships
4. Applied Sharpe Ratio optimization using SciPy
5. Generated the Efficient Frontier with 5,000 simulated portfolios
6. Backtested the optimal portfolio against an equal-weighted portfolio

## 📈 Key Results
- **Optimal Portfolio Return:** 15.0%
- **Optimal Portfolio Risk:** 26.41%
- **Sharpe Ratio:** 0.49 (vs. 0.45 for equal-weighted portfolio)

**Optimal Weights:**
- AAPL: 71.04%
- GOOGL: 14.32%
- MSFT: 12.74%
- TSLA: 1.90%
- AMZN: 0.00%

## 💡 Key Insight
The optimized portfolio achieved a better risk-adjusted return than a naive equal-weighted strategy, demonstrating the value of quantitative portfolio optimization.

## 📁 Files
- `Portfolio_Optimization.ipynb` — Full analysis notebook with code, visualizations, and results