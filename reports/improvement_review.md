# Automated improvement review

This is an evidence summary, not an automatic strategy change.
The system does not silently rewrite scoring weights.

- Evaluated observations: 823
- return_1d: n=792, mean=-0.0086, median=-0.0098, win rate=0.415, worst=-0.2146
- return_5d: n=696, mean=-0.0119, median=-0.0233, win rate=0.414, worst=-0.3837
- return_20d: n=276, mean=-0.0598, median=-0.0393, win rate=0.359, worst=-0.4641
- excess_return_1d: n=792, mean=-0.0059, median=-0.0076, win rate=0.424, worst=-0.1745
- excess_return_5d: n=696, mean=-0.0062, median=-0.0139, win rate=0.445, worst=-0.3493
- excess_return_20d: n=276, mean=-0.0392, median=-0.0216, win rate=0.442, worst=-0.5171

## Decision gate

Sample-size threshold reached for a preliminary review only.
Before changing weights, compare against market benchmarks, account for costs/slippage, check drawdowns, and use walk-forward/out-of-sample validation.

## Known limitations

- Excess returns compare with SPY for US tickers and 1306.T for Japanese tickers where benchmark data is available.
- Rows are not necessarily independent observations; the same ticker appears on multiple dates.
- Yahoo Finance data is a third-party source and can be incomplete.
- Survivorship bias and universe selection can materially inflate apparent performance.
- No profitability or predictive edge is established by this report.
