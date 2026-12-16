# Automated improvement review

This is an evidence summary, not an automatic strategy change.
The system does not silently rewrite scoring weights.

- Evaluated observations: 854
- return_1d: n=823, mean=-0.0091, median=-0.0105, win rate=0.407, worst=-0.2146
- return_5d: n=713, mean=-0.0120, median=-0.0242, win rate=0.410, worst=-0.3837
- return_20d: n=307, mean=-0.0603, median=-0.0447, win rate=0.355, worst=-0.4641
- excess_return_1d: n=823, mean=-0.0060, median=-0.0076, win rate=0.426, worst=-0.1745
- excess_return_5d: n=713, mean=-0.0057, median=-0.0123, win rate=0.445, worst=-0.3493
- excess_return_20d: n=307, mean=-0.0361, median=-0.0186, win rate=0.446, worst=-0.5171

## Decision gate

Sample-size threshold reached for a preliminary review only.
Before changing weights, compare against market benchmarks, account for costs/slippage, check drawdowns, and use walk-forward/out-of-sample validation.

## Known limitations

- Excess returns compare with SPY for US tickers and 1306.T for Japanese tickers where benchmark data is available.
- Rows are not necessarily independent observations; the same ticker appears on multiple dates.
- Yahoo Finance data is a third-party source and can be incomplete.
- Survivorship bias and universe selection can materially inflate apparent performance.
- No profitability or predictive edge is established by this report.
