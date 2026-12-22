# Automated improvement review

This is an evidence summary, not an automatic strategy change.
The system does not silently rewrite scoring weights.

- Evaluated observations: 947
- return_1d: n=916, mean=-0.0045, median=-0.0058, win rate=0.451, worst=-0.2146
- return_5d: n=840, mean=-0.0043, median=-0.0129, win rate=0.449, worst=-0.3837
- return_20d: n=448, mean=-0.0229, median=-0.0185, win rate=0.431, worst=-0.4641
- excess_return_1d: n=916, mean=-0.0031, median=-0.0038, win rate=0.457, worst=-0.1745
- excess_return_5d: n=826, mean=-0.0003, median=-0.0060, win rate=0.475, worst=-0.3493
- excess_return_20d: n=434, mean=-0.0099, median=-0.0055, win rate=0.482, worst=-0.5171

## Decision gate

Sample-size threshold reached for a preliminary review only.
Before changing weights, compare against market benchmarks, account for costs/slippage, check drawdowns, and use walk-forward/out-of-sample validation.

## Known limitations

- Excess returns compare with SPY for US tickers and 1306.T for Japanese tickers where benchmark data is available.
- Rows are not necessarily independent observations; the same ticker appears on multiple dates.
- Yahoo Finance data is a third-party source and can be incomplete.
- Survivorship bias and universe selection can materially inflate apparent performance.
- No profitability or predictive edge is established by this report.
