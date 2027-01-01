# Automated improvement review

This is an evidence summary, not an automatic strategy change.
The system does not silently rewrite scoring weights.

- Evaluated observations: 1119
- return_1d: n=1088, mean=-0.0053, median=-0.0055, win rate=0.442, worst=-0.2146
- return_5d: n=978, mean=-0.0025, median=-0.0082, win rate=0.464, worst=-0.3837
- return_20d: n=623, mean=0.0004, median=-0.0048, win rate=0.486, worst=-0.4641
- excess_return_1d: n=1088, mean=-0.0040, median=-0.0041, win rate=0.450, worst=-0.1745
- excess_return_5d: n=978, mean=-0.0019, median=-0.0051, win rate=0.474, worst=-0.3493
- excess_return_20d: n=623, mean=0.0064, median=0.0049, win rate=0.515, worst=-0.5171

## Decision gate

Sample-size threshold reached for a preliminary review only.
Before changing weights, compare against market benchmarks, account for costs/slippage, check drawdowns, and use walk-forward/out-of-sample validation.

## Known limitations

- Excess returns compare with SPY for US tickers and 1306.T for Japanese tickers where benchmark data is available.
- Rows are not necessarily independent observations; the same ticker appears on multiple dates.
- Yahoo Finance data is a third-party source and can be incomplete.
- Survivorship bias and universe selection can materially inflate apparent performance.
- No profitability or predictive edge is established by this report.
