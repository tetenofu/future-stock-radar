# Automated improvement review

This is an evidence summary, not an automatic strategy change.
The system does not silently rewrite scoring weights.

- Evaluated observations: 961
- return_1d: n=930, mean=-0.0044, median=-0.0058, win rate=0.451, worst=-0.2146
- return_5d: n=854, mean=-0.0029, median=-0.0108, win rate=0.457, worst=-0.3837
- return_20d: n=462, mean=-0.0165, median=-0.0139, win rate=0.446, worst=-0.4641
- excess_return_1d: n=930, mean=-0.0030, median=-0.0038, win rate=0.458, worst=-0.1745
- excess_return_5d: n=840, mean=0.0002, median=-0.0049, win rate=0.481, worst=-0.3493
- excess_return_20d: n=448, mean=-0.0078, median=-0.0017, win rate=0.489, worst=-0.5171

## Decision gate

Sample-size threshold reached for a preliminary review only.
Before changing weights, compare against market benchmarks, account for costs/slippage, check drawdowns, and use walk-forward/out-of-sample validation.

## Known limitations

- Excess returns compare with SPY for US tickers and 1306.T for Japanese tickers where benchmark data is available.
- Rows are not necessarily independent observations; the same ticker appears on multiple dates.
- Yahoo Finance data is a third-party source and can be incomplete.
- Survivorship bias and universe selection can materially inflate apparent performance.
- No profitability or predictive edge is established by this report.
