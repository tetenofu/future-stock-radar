# Automated improvement review

This is an evidence summary, not an automatic strategy change.
The system does not silently rewrite scoring weights.

- Evaluated observations: 871
- return_1d: n=826, mean=-0.0089, median=-0.0104, win rate=0.410, worst=-0.2146
- return_5d: n=747, mean=-0.0140, median=-0.0266, win rate=0.399, worst=-0.3837
- return_20d: n=327, mean=-0.0653, median=-0.0521, win rate=0.349, worst=-0.4641
- excess_return_1d: n=826, mean=-0.0059, median=-0.0075, win rate=0.425, worst=-0.1745
- excess_return_5d: n=747, mean=-0.0058, median=-0.0131, win rate=0.443, worst=-0.3493
- excess_return_20d: n=327, mean=-0.0375, median=-0.0198, win rate=0.440, worst=-0.5171

## Decision gate

Sample-size threshold reached for a preliminary review only.
Before changing weights, compare against market benchmarks, account for costs/slippage, check drawdowns, and use walk-forward/out-of-sample validation.

## Known limitations

- Excess returns compare with SPY for US tickers and 1306.T for Japanese tickers where benchmark data is available.
- Rows are not necessarily independent observations; the same ticker appears on multiple dates.
- Yahoo Finance data is a third-party source and can be incomplete.
- Survivorship bias and universe selection can materially inflate apparent performance.
- No profitability or predictive edge is established by this report.
