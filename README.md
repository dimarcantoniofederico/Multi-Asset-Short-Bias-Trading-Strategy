# Multi-Asset Short-Bias Trading Strategy

### Technical Indicators + Voting System + Backtest

-----

##  Description

This project implements a **systematic short-bias trading strategy** on a multi-asset equity portfolio.
The strategy identifies overbought conditions using a **voting system** based on four technical indicators,
generates trading signals, and evaluates performance against a Buy & Hold benchmark through backtesting.

-----

##  Objective

- Detect overbought regimes across multiple assets using a combination of technical indicators
- Generate SHORT signals when at least 3 out of 4 indicators agree on overbought conditions
- Backtest the strategy on real market data and compare results vs. Buy & Hold

-----

##  Strategy Logic

The signal generation system assigns a **vote** (0 or 1) to each indicator:

|Indicator                 |SHORT signal triggered when           |
|--------------------------|--------------------------------------|
|RSI (14)                  |RSI > 70 (overbought)                 |
|Z-score (20d)             |Z > +2 standard deviations            |
|Bollinger Bands (20d, k=2)|Price above upper band                |
|SMA50 spread              |Price > 5% above 50-day moving average|

- **SHORT signal (-1)**: at least 3 votes agree → enter short position next day
- **CLOSE signal (+1)**: RSI drops below 30 (oversold) → close position next day
- **Neutral (0)**: otherwise

-----

##  How to Run

```bash
# Install dependencies
pip install pandas numpy matplotlib

# Open the notebook
jupyter notebook Sf_project_ML.ipynb
```

The notebook expects a file `Prezzi_Chiusura_USD.csv` in the same directory,
with a `Data` column (date index) and one column per asset (closing prices in USD).

-----

##  Pipeline Overview

**1. Data Loading & Cleaning**

- Load daily closing prices from CSV
- Remove rows where all assets are NaN (weekends/global holidays)
- Forward fill for local holidays (e.g. Saudi Aramco)
- Compute daily log-returns

**2. Technical Indicators**

- RSI with exponential weighted moving average
- Simple and Exponential Moving Averages (SMA20, SMA50, EMA20)
- Z-score of price relative to 20-day rolling mean
- Bollinger Bands (20-day window, k=2)

**3. Signal Generation**

- Voting system: each indicator contributes 1 vote if overbought condition is met
- SHORT if total votes ≥ 3; CLOSE if RSI < 30

**4. Backtesting**

- Signal of day t applied at day t+1 (no look-ahead bias)
- Equally weighted portfolio across all assets
- Cumulative returns compared vs. Buy & Hold benchmark
