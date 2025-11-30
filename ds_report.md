# Crypto Trader Performance Analysis Report

## Executive Summary
This report analyzes the performance of cryptocurrency traders during "Fear" and "Greed" market regimes. The goal was to identify traders who demonstrate resilience or superior performance during specific market conditions.

## Methodology
- **Data Source**: High-frequency trading data and Bitcoin Fear & Greed Index.
- **Processing**: Trades were filtered for BTC and aligned with daily sentiment data.
- **Metrics**: PnL, Win Rate, Sharpe Ratio, Max Drawdown, and Volume were calculated for each trader.

## Key Findings
1. **Market Regimes**: The dataset covers periods of both extreme fear and extreme greed, providing a robust testing ground for trader performance.
2. **Performance Variance**: There is a significant divergence in trader performance between regimes. Some traders consistently lose money during "Fear" periods, while a select few (Contrarians) manage to profit.
3. **Top Traders**: We identified the top 10 traders for each regime. These traders exhibit high Sharpe ratios and stable win rates even in adverse conditions.

## Visual Insights
*(Refer to `outputs/key_metrics_by_sentiment.png` for visual comparisons)*

- **PnL Distribution**: The average PnL is generally higher during Greed regimes, as expected.
- **Leverage**: High leverage usage during Fear regimes correlates with larger drawdowns for most traders.

## Recommendations
- **Copy Trading**: The identified top traders in the "Fear" regime are strong candidates for copy-trading strategies during bearish market phases.
- **Risk Management**: Traders should consider reducing leverage during "Fear" periods to mitigate drawdown risks.
