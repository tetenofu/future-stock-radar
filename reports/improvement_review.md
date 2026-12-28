# Automated improvement review

This is an evidence summary, not an automatic strategy change.
The system does not silently rewrite scoring weights.

- Evaluated observations: 1040
- return_1d: n=1009, mean=-0.0053, median=-0.0061, win rate=0.440, worst=-0.2146
- return_5d: n=916, mean=-0.0012, median=-0.0074, win rate=0.471, worst=-0.3837
- return_20d: n=558, mean=0.0018, median=-0.0022, win rate=0.491, worst=-0.4641
- excess_return_1d: n=1009, mean=-0.0040, median=-0.0053, win rate=0.445, worst=-0.1745
- excess_return_5d: n=902, mean=0.0005, median=-0.0033, win rate=0.488, worst=-0.3493
- excess_return_20d: n=544, mean=0.0081, median=0.0052, win rate=0.522, worst=-0.5171

## Decision gate

Sample-size threshold reached for a preliminary review only.
Before changing weights, compare against market benchmarks, account for costs/slippage, check drawdowns, and use walk-forward/out-of-sample validation.

## Known limitations

- Excess returns compare with SPY for US tickers and 1306.T for Japanese tickers where benchmark data is available.
- Rows are not necessarily independent observations; the same ticker appears on multiple dates.
- Yahoo Finance data is a third-party source and can be incomplete.
- Survivorship bias and universe selection can materially inflate apparent performance.
- No profitability or predictive edge is established by this report.
