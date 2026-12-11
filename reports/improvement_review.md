# Automated improvement review

This is an evidence summary, not an automatic strategy change.
The system does not silently rewrite scoring weights.

- Evaluated observations: 809
- return_1d: n=778, mean=-0.0091, median=-0.0104, win rate=0.411, worst=-0.2146
- return_5d: n=668, mean=-0.0116, median=-0.0222, win rate=0.424, worst=-0.3837
- return_20d: n=248, mean=-0.0621, median=-0.0361, win rate=0.371, worst=-0.4641
- excess_return_1d: n=778, mean=-0.0062, median=-0.0078, win rate=0.423, worst=-0.1745
- excess_return_5d: n=668, mean=-0.0067, median=-0.0127, win rate=0.448, worst=-0.3493
- excess_return_20d: n=248, mean=-0.0428, median=-0.0199, win rate=0.448, worst=-0.5171

## Decision gate

Sample-size threshold reached for a preliminary review only.
Before changing weights, compare against market benchmarks, account for costs/slippage, check drawdowns, and use walk-forward/out-of-sample validation.

## Known limitations

- Excess returns compare with SPY for US tickers and 1306.T for Japanese tickers where benchmark data is available.
- Rows are not necessarily independent observations; the same ticker appears on multiple dates.
- Yahoo Finance data is a third-party source and can be incomplete.
- Survivorship bias and universe selection can materially inflate apparent performance.
- No profitability or predictive edge is established by this report.
