# Automated improvement review

This is an evidence summary, not an automatic strategy change.
The system does not silently rewrite scoring weights.

- Evaluated observations: 778
- return_1d: n=747, mean=-0.0090, median=-0.0093, win rate=0.419, worst=-0.2146
- return_5d: n=637, mean=-0.0102, median=-0.0189, win rate=0.435, worst=-0.3837
- return_20d: n=231, mean=-0.0583, median=-0.0288, win rate=0.385, worst=-0.4641
- excess_return_1d: n=747, mean=-0.0064, median=-0.0074, win rate=0.428, worst=-0.1745
- excess_return_5d: n=623, mean=-0.0057, median=-0.0096, win rate=0.462, worst=-0.3493
- excess_return_20d: n=217, mean=-0.0400, median=-0.0116, win rate=0.465, worst=-0.5171

## Decision gate

Sample-size threshold reached for a preliminary review only.
Before changing weights, compare against market benchmarks, account for costs/slippage, check drawdowns, and use walk-forward/out-of-sample validation.

## Known limitations

- Excess returns compare with SPY for US tickers and 1306.T for Japanese tickers where benchmark data is available.
- Rows are not necessarily independent observations; the same ticker appears on multiple dates.
- Yahoo Finance data is a third-party source and can be incomplete.
- Survivorship bias and universe selection can materially inflate apparent performance.
- No profitability or predictive edge is established by this report.
