# Automated improvement review

This is an evidence summary, not an automatic strategy change.
The system does not silently rewrite scoring weights.

- Evaluated observations: 575
- return_1d: n=544, mean=-0.0128, median=-0.0127, win rate=0.395, worst=-0.2146
- return_5d: n=420, mean=-0.0446, median=-0.0453, win rate=0.329, worst=-0.3837
- return_20d: n=17, mean=-0.0709, median=-0.0544, win rate=0.471, worst=-0.3388
- excess_return_1d: n=544, mean=-0.0100, median=-0.0095, win rate=0.404, worst=-0.1745
- excess_return_5d: n=420, mean=-0.0318, median=-0.0335, win rate=0.374, worst=-0.3493
- excess_return_20d: n=17, mean=-0.0414, median=-0.0249, win rate=0.471, worst=-0.3094

## Decision gate

Sample-size threshold reached for a preliminary review only.
Before changing weights, compare against market benchmarks, account for costs/slippage, check drawdowns, and use walk-forward/out-of-sample validation.

## Known limitations

- Excess returns compare with SPY for US tickers and 1306.T for Japanese tickers where benchmark data is available.
- Rows are not necessarily independent observations; the same ticker appears on multiple dates.
- Yahoo Finance data is a third-party source and can be incomplete.
- Survivorship bias and universe selection can materially inflate apparent performance.
- No profitability or predictive edge is established by this report.
