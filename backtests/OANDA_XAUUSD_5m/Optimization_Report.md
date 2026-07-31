# OANDA XAUUSD 5m — Optimization Report

## Dataset

- Source: OANDA practice API, XAUUSD
- Window: 2026-06-01 18:11 UTC to 2026-07-31 18:10 UTC (~60 days)
- M1 rows: 60,064
- Execution model: bid/ask approximation, next-bar fills
- Splits: 2/3 development, 1/3 untouched test
- No live orders placed

## 1m vs 5m timeframe comparison

| Timeframe | Trades (test) | Net ($) | Win rate | Profit factor | Max DD ($) |
|---:|---:|---:|---:|---:|---:|
| 1m | 2,587 | -14,291.65 | 32.5% | 0.669 | 14,565.00 |
| 5m | 867 | -4,406.13 | 42.1% | 0.780 | 4,413.23 |

Decision: 5m is clearly better than 1m, but the unoptimised strategy is
still unprofitable on the untouched test.

## Session scan

- Development-selected UTC hours: {2, 8, 15, 18, 19, 21}
- 5m untouched test with selected hours: net -$189.20, PF 0.954, 47.5% win
- 5m untouched test all hours: net -$4,406.13, PF 0.780, 42.1% win

The hour filter alone eliminates ~95% of the residual loss at the cost of
about 75% of the trade count.

## Frozen optimization winner

| Parameter | Value |
|---|---|
| EMA fast | 9 |
| EMA slow | 18 |
| RSI period | 14 |
| BB period | 20 |
| ATR period | 14 |
| RSI overbought | 70 |
| RSI oversold | 30 |
| Stop-loss ATR multiple | 2.0 |
| Take-profit ATR multiple | 2.5 |
| Max hold bars | 3 |
| Cooldown bars | 1 |
| Units | 10 |

## Results

| Slice | Trades | Net ($) | Win rate | Profit factor | Max DD ($) | Avg/trade ($) |
|---|---:|---:|---:|---:|---:|---:|
| Development (frozen params) | 315 | +3,506.41 | 53.0% | 1.549 | 729.38 | +11.13 |
| Untouched test, all hours | 709 | -2,424.19 | 42.6% | 0.851 | 3,337.22 | -3.42 |
| Untouched test, selected hours | 172 | +322.51 | 47.1% | 1.094 | 547.50 | +1.88 |

## Interpretation

The optimized time-filtered configuration is marginally positive on the
untouched test (PF 1.094), but the edge is too weak and overfit-prone to
justify a live deployment automatically. The selected-hour filter is the
majority of the edge; removing it flips the test negative.

## Conclusion

The frozen configuration is appropriate for TradingView Strategy Tester
research and paper forward testing only. Promotion to live trading requires
a separate governance decision with a multi-regime validation sweep.
