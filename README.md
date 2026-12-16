# Multi-Asset Quantitative Signal Research & Backtesting

## Overview

This project explores a systematic momentum-based trading strategy across multiple financial markets.

The strategy uses historical price movements to identify assets exhibiting positive momentum and constructs a portfolio based on those signals.

The objective is to investigate whether a simple momentum approach can be systematically implemented and evaluated while accounting for signal timing and transaction costs.

## Assets

The strategy covers six instruments:

- Bitcoin (BTC)
- S&P 500
- Four foreign exchange instruments

## Tools & Libraries

- Python
- pandas
- NumPy
- yfinance
- Matplotlib

## Strategy Methodology

### 1. Momentum Signal Generation

A 20-day momentum measure is used to identify assets with positive price momentum.

### 2. Portfolio Construction

Assets with positive momentum are selected and assigned equal portfolio weights.

### 3. Signal Timing

Signals are shifted by one period before portfolio returns are calculated. This helps prevent look-ahead bias by ensuring that a signal is not used before it would have been available.

### 4. Transaction Costs

A transaction cost of 5 basis points is applied based on portfolio turnover.

### 5. Backtesting

The historical dataset is separated chronologically:

- 70% in-sample data
- 30% out-of-sample data

The out-of-sample period is used to examine strategy behaviour on observations not used in the initial research period.

## Performance Evaluation

The strategy is evaluated using:

- Annualised returns
- Annualised volatility
- Sharpe ratio
- Maximum drawdown

These metrics provide different perspectives on profitability, risk and downside performance.

## Key Quantitative Concepts

- Momentum investing
- Multi-asset allocation
- Signal generation
- Portfolio turnover
- Transaction-cost modelling
- Look-ahead bias prevention
- Out-of-sample testing
- Risk-adjusted performance evaluation

## Limitations

- Historical momentum does not guarantee future performance.
- Results can be sensitive to the selected lookback period.
- Transaction costs may differ from actual execution costs.
- Historical backtests do not fully account for liquidity, slippage or market impact.
- Further robustness testing is required before considering live deployment.

## Future Improvements

- Compare momentum with alternative signal-generation methods.
- Introduce volatility-based position sizing.
- Evaluate different transaction-cost assumptions.
- Perform walk-forward validation.
- Compare against a consistently cost-adjusted benchmark.
- Investigate performance across different market regimes.

## Disclaimer

This project is for educational and quantitative research purposes only. Backtested performance does not guarantee future results.
