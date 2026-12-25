# Automated improvement review

This is an evidence summary, not an automatic strategy change.
The system does not silently rewrite scoring weights.

- Evaluated observations: 1023
- return_1d: n=992, mean=-0.0050, median=-0.0056, win rate=0.448, worst=-0.2146
- return_5d: n=916, mean=-0.0012, median=-0.0074, win rate=0.471, worst=-0.3837
- return_20d: n=541, mean=0.0002, median=-0.0029, win rate=0.488, worst=-0.4641
- excess_return_1d: n=992, mean=-0.0038, median=-0.0046, win rate=0.450, worst=-0.1745
- excess_return_5d: n=902, mean=0.0005, median=-0.0033, win rate=0.488, worst=-0.3493
- excess_return_20d: n=527, mean=0.0072, median=0.0050, win rate=0.520, worst=-0.5171

## Decision gate

Sample-size threshold reached for a preliminary review only.
Before changing weights, compare against market benchmarks, account for costs/slippage, check drawdowns, and use walk-forward/out-of-sample validation.

## Known limitations

- Excess returns compare with SPY for US tickers and 1306.T for Japanese tickers where benchmark data is available.
- Rows are not necessarily independent observations; the same ticker appears on multiple dates.
- Yahoo Finance data is a third-party source and can be incomplete.
- Survivorship bias and universe selection can materially inflate apparent performance.
- No profitability or predictive edge is established by this report.
