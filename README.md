# ia-finance
import yfinance as yf

ibov = yf.download("^BVSP", start="2020-01-01", end="2025-11-19")
ibov
