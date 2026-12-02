# Automated improvement review

This is an evidence summary, not an automatic strategy change.
The system does not silently rewrite scoring weights.

- Evaluated observations: 606
- return_1d: n=575, mean=-0.0100, median=-0.0113, win rate=0.416, worst=-0.2146
- return_5d: n=479, mean=-0.0241, median=-0.0303, win rate=0.403, worst=-0.3837
- return_20d: n=62, mean=-0.0893, median=-0.0767, win rate=0.258, worst=-0.3702
- excess_return_1d: n=575, mean=-0.0080, median=-0.0087, win rate=0.423, worst=-0.1745
- excess_return_5d: n=479, mean=-0.0179, median=-0.0219, win rate=0.420, worst=-0.3493
- excess_return_20d: n=62, mean=-0.0741, median=-0.0703, win rate=0.339, worst=-0.3572

## Decision gate

Sample-size threshold reached for a preliminary review only.
Before changing weights, compare against market benchmarks, account for costs/slippage, check drawdowns, and use walk-forward/out-of-sample validation.

## Known limitations

- Excess returns compare with SPY for US tickers and 1306.T for Japanese tickers where benchmark data is available.
- Rows are not necessarily independent observations; the same ticker appears on multiple dates.
- Yahoo Finance data is a third-party source and can be incomplete.
- Survivorship bias and universe selection can materially inflate apparent performance.
- No profitability or predictive edge is established by this report.
