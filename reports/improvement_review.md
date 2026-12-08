# Automated improvement review

This is an evidence summary, not an automatic strategy change.
The system does not silently rewrite scoring weights.

- Evaluated observations: 716
- return_1d: n=685, mean=-0.0095, median=-0.0091, win rate=0.418, worst=-0.2146
- return_5d: n=592, mean=-0.0069, median=-0.0121, win rate=0.453, worst=-0.3837
- return_20d: n=169, mean=-0.0523, median=-0.0164, win rate=0.414, worst=-0.4641
- excess_return_1d: n=685, mean=-0.0075, median=-0.0080, win rate=0.425, worst=-0.1745
- excess_return_5d: n=592, mean=-0.0044, median=-0.0075, win rate=0.471, worst=-0.3493
- excess_return_20d: n=169, mean=-0.0408, median=-0.0116, win rate=0.467, worst=-0.5171

## Decision gate

Sample-size threshold reached for a preliminary review only.
Before changing weights, compare against market benchmarks, account for costs/slippage, check drawdowns, and use walk-forward/out-of-sample validation.

## Known limitations

- Excess returns compare with SPY for US tickers and 1306.T for Japanese tickers where benchmark data is available.
- Rows are not necessarily independent observations; the same ticker appears on multiple dates.
- Yahoo Finance data is a third-party source and can be incomplete.
- Survivorship bias and universe selection can materially inflate apparent performance.
- No profitability or predictive edge is established by this report.
