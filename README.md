# Crypto Trader Performance Analysis

## Overview
This project analyzes the performance of cryptocurrency traders during different market sentiment regimes, specifically focusing on "Fear" and "Greed" periods in the Bitcoin market. The analysis aims to identify traders who perform well in specific market conditions, such as contrarian traders who excel during periods of fear.

The project involves fetching high-frequency trading data and daily Bitcoin Fear & Greed Index data, processing and merging these datasets, and calculating various performance metrics for each trader.

## Features
-   **Data Ingestion**: Automatically downloads historical trader data and Bitcoin Fear & Greed Index data from Google Drive.
-   **Data Preprocessing**:
    -   Converts timestamps to datetime objects.
    -   Filters for Bitcoin (BTC) trades.
    -   Aligns high-frequency trade data with daily sentiment data using forward filling.
-   **Metric Calculation**: Calculates key performance indicators (KPIs) for each trader under different sentiment regimes:
    -   **Total PnL**: Total Profit and Loss.
    -   **Win Rate**: Percentage of profitable trades.
    -   **Sharpe Ratio**: Risk-adjusted return.
    -   **Max Drawdown**: Maximum observed loss from a peak to a trough.
    -   **Average Volume & Leverage**: Insights into trading style.
-   **Statistical Analysis**: Performs T-tests to determine if there is a statistically significant difference in trader performance (PnL and Sharpe Ratio) between Fear and Greed regimes.
-   **Visualization**: Generates bar charts to visualize average PnL, Leverage, Win Rate, and Trading Volume across different sentiment regimes.
-   **Top Performer Identification**: Identifies and lists the top 10 traders in "Fear" and "Greed" regimes based on a composite score of Sharpe Ratio, Win Rate, and PnL.

## Installation
To run this analysis, you need the following Python libraries:

```bash
pip install pandas numpy matplotlib seaborn scipy gdown
```

## Usage
1.  Clone the repository or download the `notebook_1.ipynb` file.
2.  Open the notebook in Jupyter Notebook or Google Colab.
3.  Run the cells sequentially.
    -   The notebook will automatically download the required datasets (`historical_trader_data.csv` and `bitcoin_fear_greed.csv`).
    -   It will create `csv_files` and `outputs` directories.
    -   Processed data and visualizations will be saved in the `outputs/` directory.

## Results
The analysis provides insights into how market sentiment affects trader performance. Key outputs include:
-   **`outputs/key_metrics_by_sentiment.png`**: A visualization comparing average metrics across sentiment regimes.
-   **Top Traders Tables**: Lists of top-performing traders in Fear and Greed regimes, which can be used for further analysis or copy-trading strategies.

## Data Sources
-   **Trader Data**: Historical trade data (anonymized).
-   **Sentiment Data**: Bitcoin Fear & Greed Index.
