# Automated improvement review

This is an evidence summary, not an automatic strategy change.
The system does not silently rewrite scoring weights.

- Evaluated observations: 992
- return_1d: n=961, mean=-0.0050, median=-0.0057, win rate=0.447, worst=-0.2146
- return_5d: n=885, mean=-0.0014, median=-0.0085, win rate=0.468, worst=-0.3837
- return_20d: n=510, mean=-0.0048, median=-0.0067, win rate=0.473, worst=-0.4641
- excess_return_1d: n=961, mean=-0.0037, median=-0.0043, win rate=0.454, worst=-0.1745
- excess_return_5d: n=871, mean=0.0011, median=-0.0031, win rate=0.490, worst=-0.3493
- excess_return_20d: n=496, mean=0.0023, median=0.0029, win rate=0.508, worst=-0.5171

## Decision gate

Sample-size threshold reached for a preliminary review only.
Before changing weights, compare against market benchmarks, account for costs/slippage, check drawdowns, and use walk-forward/out-of-sample validation.

## Known limitations

- Excess returns compare with SPY for US tickers and 1306.T for Japanese tickers where benchmark data is available.
- Rows are not necessarily independent observations; the same ticker appears on multiple dates.
- Yahoo Finance data is a third-party source and can be incomplete.
- Survivorship bias and universe selection can materially inflate apparent performance.
- No profitability or predictive edge is established by this report.
