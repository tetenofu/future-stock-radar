# Automated improvement review

This is an evidence summary, not an automatic strategy change.
The system does not silently rewrite scoring weights.

- Evaluated observations: 933
- return_1d: n=902, mean=-0.0047, median=-0.0062, win rate=0.447, worst=-0.2146
- return_5d: n=826, mean=-0.0051, median=-0.0157, win rate=0.441, worst=-0.3837
- return_20d: n=420, mean=-0.0335, median=-0.0285, win rate=0.405, worst=-0.4641
- excess_return_1d: n=902, mean=-0.0031, median=-0.0042, win rate=0.453, worst=-0.1745
- excess_return_5d: n=826, mean=-0.0000, median=-0.0060, win rate=0.476, worst=-0.3493
- excess_return_20d: n=420, mean=-0.0141, median=-0.0064, win rate=0.471, worst=-0.5171

## Decision gate

Sample-size threshold reached for a preliminary review only.
Before changing weights, compare against market benchmarks, account for costs/slippage, check drawdowns, and use walk-forward/out-of-sample validation.

## Known limitations

- Excess returns compare with SPY for US tickers and 1306.T for Japanese tickers where benchmark data is available.
- Rows are not necessarily independent observations; the same ticker appears on multiple dates.
- Yahoo Finance data is a third-party source and can be incomplete.
- Survivorship bias and universe selection can materially inflate apparent performance.
- No profitability or predictive edge is established by this report.
