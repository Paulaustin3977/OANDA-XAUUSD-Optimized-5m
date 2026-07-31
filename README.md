# OANDA XAUUSD Optimized 5m — TradingView Research Strategy

Research-only Pine Script v6 strategy for the OANDA XAUUSD 5-minute
timeframe, frozen from an optimization scan over 60 days of OANDA
practice data.

## Status

- Component: OANDA XAUUSD Optimized 5m
- Initial release: v1.0
- Classification: Research / paper Strategy Tester only
- Live-trading approval: **NOT** granted

## Frozen parameters

- EMA 9 / 18
- RSI 14
- Bollinger 20 (middle-band confirmation)
- ATR 14
- Stop 2.0x ATR
- Target 2.5x ATR
- Max hold: 3 bars
- Cooldown: 1 bar
- Units: 10
- UTC hour filter: {2, 8, 15, 18, 19, 21}

## Backtest headline

| Slice | Trades | Net ($) | Win rate | Profit factor |
|---|---:|---:|---:|---:|
| Development (frozen params) | 315 | +3,506.41 | 53.0% | 1.549 |
| Untouched test, selected hours | 172 | +322.51 | 47.1% | 1.094 |
| Untouched test, all hours | 709 | -2,424.19 | 42.6% | 0.851 |

The selected-hour filter is the majority of the edge. The untouched test
PF of 1.094 is too close to 1.0 to authorise a live deployment.

## Repository layout

- `pine/development/` — Pine Script v6 source
- `specifications/` — Component specification
- `backtests/` — Optimization report and frozen test trade ledger
- `research/` — Development journal
- `tests/` — Acceptance criteria
- `docs/governance/` — Subsystem integration notes

## Deployment

This strategy is a TradingView Pine Script v6 `strategy()`. Drop the
contents of `pine/development/OANDA_XAUUSD_Optimized_5m_Current.pine`
into the TradingView Pine Editor and click "Add to chart".

## Relationship to ATT-Trading-Framework

This repository is a companion to `Paulaustin3977/ATT-Trading-Framework`,
not a submodule. The canonical ATE Pine verifier forbids `strategy(` calls
in the indicator path, so the research strategy lives here in its own
repository. The integration plan is documented in the ATT framework at
`docs/subsystems/TradingView/`.

## Licence

Internal — Austin Trading Team. Not released under an open-source licence.
