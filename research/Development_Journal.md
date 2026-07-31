# OANDA XAUUSD Optimized 5m — Development Journal

## Task

Convert the previously profitable-in-development-but-failing-on-untouched-test
1-minute OANDA gold scalper into a research-grade 5-minute strategy, freeze
the optimized parameters, and ship a TradingView Pine Script v6 research
strategy. The previous 1-minute version recorded 26.7% win rate over 15
completed trades with -$121.90 realized loss during a choppy session.

## Tools used

- OANDA practice REST API (read-only for backtest data)
- Python 3.9 (NumPy, Pandas) for backtest and parameter scan
- TradingView Pine Script v6 strategy
- ATT-Trading-Framework governance references

## Sources

- Source session: `@session:default/20260731_204201_c616b5` (Open OANDA Scalper Session)
- Optimization parent: `@session:default/20260731_190532_8a568a` (OANDA Scalper Backtesting Optimization)
- Frozen optimization report: `backtests/OANDA_XAUUSD_5m/Optimization_Report.md`
- Frozen test trade ledger: `backtests/OANDA_XAUUSD_5m/frozen_test_trades.csv`

## Outcome

- 60-day OANDA practice dataset (60,064 M1 candles) used as evidence input.
- 1m vs 5m comparison: 5m materially better equity (PF 0.78 vs 0.67) but still
  unprofitable on the untouched test.
- Hour scan selected UTC {2, 8, 15, 18, 19, 21}.
- Frozen strategy: 5m, EMA 9/18, RSI 14, BB 20, ATR 14, SL 2.0xATR, TP 2.5xATR,
  max-hold 3 bars, cooldown 1 bar, units 10.
- Development result with frozen params: +$3,506.41 (PF 1.549, 53.0% win).
- Untouched test with selected hours: +$322.51 (PF 1.094, 47.1% win).
- Untouched test all hours: -$2,424.19 (PF 0.851) — selected-hour filter is the
  majority of the edge.
- Pine Script v6 research strategy written with `strategy()` entry/exit and
  no `alertcondition` / `alert()` / webhook.

## Things that worked

- Frozen-parameter discipline preserved the optimization → deployment link.
- Script blocked entries outside the selected UTC hours.
- ATR brackets attached at entry, not bar-close lag.
- One-bar cooldown prevented immediate re-entry after stops.

## Things that did not work

- The untouched test PF of 1.094 is too close to 1.0 — edge is statistically
  fragile and one bad regime can flip it negative.
- Desktop automation of TradingView.app did not complete in the original
  session (`osascript` returned -600 on the unminimized window probe). The
  decision was to ship the Pine Script as paper research rather than rely on
  the failed desktop automation path.
- The Sharpe of the frozen test is not reportable from the available
  artefacts and remains a follow-up.

## Learning points

- A single 60-day practice window is not enough to authorise a live strategy.
- "Specific-UTC-hour" research findings must be re-validated across more
  regimes or risk per-sample overfitting.
- The Pine Script intentionally keeps `strategy()` for Strategy Tester
  portability; live TradingView deployment is a separate governance step.
- Integrating the optimized config into the ATT framework required a
  TradingView subsystem mirror rather than direct Pine inclusion because
  the canonical ATE verifier forbids `strategy(` calls in `pine/`.

## Next proposed task

v1.1 research diagnostics:

- Export Strategy Tester trade CSV for the selected-hours test.
- Add a walk-forward rolling-window validation harness.
- Re-test on a second OANDA practice window before considering the strategy
  for ATT-framework integration.
- Document a path to convert the strategy into an `indicator()` envelope
  that satisfies the ATE canonical verifier if ATT promotional work begins.
