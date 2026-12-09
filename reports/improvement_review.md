# Automated improvement review

This is an evidence summary, not an automatic strategy change.
The system does not silently rewrite scoring weights.

- Evaluated observations: 747
- return_1d: n=716, mean=-0.0082, median=-0.0076, win rate=0.432, worst=-0.2146
- return_5d: n=609, mean=-0.0076, median=-0.0156, win rate=0.452, worst=-0.3837
- return_20d: n=200, mean=-0.0507, median=-0.0169, win rate=0.420, worst=-0.4641
- excess_return_1d: n=716, mean=-0.0064, median=-0.0069, win rate=0.436, worst=-0.1745
- excess_return_5d: n=609, mean=-0.0047, median=-0.0079, win rate=0.471, worst=-0.3493
- excess_return_20d: n=200, mean=-0.0395, median=-0.0089, win rate=0.475, worst=-0.5171

## Decision gate

Sample-size threshold reached for a preliminary review only.
Before changing weights, compare against market benchmarks, account for costs/slippage, check drawdowns, and use walk-forward/out-of-sample validation.

## Known limitations

- Excess returns compare with SPY for US tickers and 1306.T for Japanese tickers where benchmark data is available.
- Rows are not necessarily independent observations; the same ticker appears on multiple dates.
- Yahoo Finance data is a third-party source and can be incomplete.
- Survivorship bias and universe selection can materially inflate apparent performance.
- No profitability or predictive edge is established by this report.
