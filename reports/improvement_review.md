# Automated improvement review

This is an evidence summary, not an automatic strategy change.
The system does not silently rewrite scoring weights.

- Evaluated observations: 685
- return_1d: n=654, mean=-0.0098, median=-0.0106, win rate=0.416, worst=-0.2146
- return_5d: n=575, mean=-0.0057, median=-0.0131, win rate=0.457, worst=-0.3837
- return_20d: n=138, mean=-0.0538, median=-0.0224, win rate=0.399, worst=-0.4595
- excess_return_1d: n=654, mean=-0.0077, median=-0.0086, win rate=0.424, worst=-0.1745
- excess_return_5d: n=575, mean=-0.0037, median=-0.0075, win rate=0.473, worst=-0.3493
- excess_return_20d: n=138, mean=-0.0391, median=-0.0089, win rate=0.471, worst=-0.4489

## Decision gate

Sample-size threshold reached for a preliminary review only.
Before changing weights, compare against market benchmarks, account for costs/slippage, check drawdowns, and use walk-forward/out-of-sample validation.

## Known limitations

- Excess returns compare with SPY for US tickers and 1306.T for Japanese tickers where benchmark data is available.
- Rows are not necessarily independent observations; the same ticker appears on multiple dates.
- Yahoo Finance data is a third-party source and can be incomplete.
- Survivorship bias and universe selection can materially inflate apparent performance.
- No profitability or predictive edge is established by this report.
