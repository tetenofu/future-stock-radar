# Automated improvement review

This is an evidence summary, not an automatic strategy change.
The system does not silently rewrite scoring weights.

- Evaluated observations: 654
- return_1d: n=623, mean=-0.0080, median=-0.0085, win rate=0.429, worst=-0.2146
- return_5d: n=544, mean=-0.0064, median=-0.0163, win rate=0.452, worst=-0.3837
- return_20d: n=124, mean=-0.0550, median=-0.0340, win rate=0.395, worst=-0.3845
- excess_return_1d: n=623, mean=-0.0066, median=-0.0077, win rate=0.433, worst=-0.1745
- excess_return_5d: n=544, mean=-0.0043, median=-0.0089, win rate=0.461, worst=-0.3493
- excess_return_20d: n=124, mean=-0.0403, median=-0.0160, win rate=0.468, worst=-0.3818

## Decision gate

Sample-size threshold reached for a preliminary review only.
Before changing weights, compare against market benchmarks, account for costs/slippage, check drawdowns, and use walk-forward/out-of-sample validation.

## Known limitations

- Excess returns compare with SPY for US tickers and 1306.T for Japanese tickers where benchmark data is available.
- Rows are not necessarily independent observations; the same ticker appears on multiple dates.
- Yahoo Finance data is a third-party source and can be incomplete.
- Survivorship bias and universe selection can materially inflate apparent performance.
- No profitability or predictive edge is established by this report.
