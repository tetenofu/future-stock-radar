# Automated improvement review

This is an evidence summary, not an automatic strategy change.
The system does not silently rewrite scoring weights.

- Evaluated observations: 637
- return_1d: n=606, mean=-0.0088, median=-0.0088, win rate=0.426, worst=-0.2146
- return_5d: n=510, mean=-0.0138, median=-0.0222, win rate=0.431, worst=-0.3837
- return_20d: n=90, mean=-0.0762, median=-0.0644, win rate=0.333, worst=-0.3845
- excess_return_1d: n=606, mean=-0.0073, median=-0.0078, win rate=0.432, worst=-0.1745
- excess_return_5d: n=510, mean=-0.0104, median=-0.0129, win rate=0.447, worst=-0.3493
- excess_return_20d: n=90, mean=-0.0634, median=-0.0514, win rate=0.400, worst=-0.3818

## Decision gate

Sample-size threshold reached for a preliminary review only.
Before changing weights, compare against market benchmarks, account for costs/slippage, check drawdowns, and use walk-forward/out-of-sample validation.

## Known limitations

- Excess returns compare with SPY for US tickers and 1306.T for Japanese tickers where benchmark data is available.
- Rows are not necessarily independent observations; the same ticker appears on multiple dates.
- Yahoo Finance data is a third-party source and can be incomplete.
- Survivorship bias and universe selection can materially inflate apparent performance.
- No profitability or predictive edge is established by this report.
