# Automated improvement review

This is an evidence summary, not an automatic strategy change.
The system does not silently rewrite scoring weights.

- Evaluated observations: 885
- return_1d: n=854, mean=-0.0073, median=-0.0086, win rate=0.423, worst=-0.2146
- return_5d: n=761, mean=-0.0127, median=-0.0246, win rate=0.405, worst=-0.3837
- return_20d: n=355, mean=-0.0545, median=-0.0395, win rate=0.369, worst=-0.4641
- excess_return_1d: n=854, mean=-0.0044, median=-0.0063, win rate=0.440, worst=-0.1745
- excess_return_5d: n=761, mean=-0.0044, median=-0.0114, win rate=0.453, worst=-0.3493
- excess_return_20d: n=355, mean=-0.0280, median=-0.0126, win rate=0.459, worst=-0.5171

## Decision gate

Sample-size threshold reached for a preliminary review only.
Before changing weights, compare against market benchmarks, account for costs/slippage, check drawdowns, and use walk-forward/out-of-sample validation.

## Known limitations

- Excess returns compare with SPY for US tickers and 1306.T for Japanese tickers where benchmark data is available.
- Rows are not necessarily independent observations; the same ticker appears on multiple dates.
- Yahoo Finance data is a third-party source and can be incomplete.
- Survivorship bias and universe selection can materially inflate apparent performance.
- No profitability or predictive edge is established by this report.
