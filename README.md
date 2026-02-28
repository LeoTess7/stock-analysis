# 📈 Stock Market Analysis

Exploratory analysis of stock market data using Python and Yahoo Finance.
Data is fetched live — no static CSV files.

## Features
- Historical price visualization for any ticker
- Multi-stock growth comparison (normalized)
- 50-day and 200-day moving averages
- Daily returns analysis
- Best and worst performing months

## Key Findings
- Tesla showed the highest volatility and growth peak among the four stocks
- Apple and Microsoft showed the most consistent upward trends
- Q4 (Oct–Dec) historically shows strong returns for Apple
- 2022 was a brutal year across all four tickers

## Tech Stack
- Python 3.9
- yfinance
- pandas
- matplotlib
- seaborn
- Jupyter Notebook

## How to run
1. Clone this repo
2. Install dependencies: `pip install -r requirements.txt`
3. Open `stocks.ipynb`
4. Run all cells — data is fetched live from Yahoo Finance

## Customize it
Change the `tickers` list in Cell 4 to any stocks you want:
```python
tickers = ["AAPL", "GOOGL", "MSFT", "TSLA"]
```