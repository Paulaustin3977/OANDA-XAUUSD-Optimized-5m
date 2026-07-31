# OANDA XAUUSD Optimized 5m — Acceptance Criteria

## Compilation

- [ ] TradingView Pine Editor compiles with zero errors
- [ ] No material warnings
- [ ] Release and development files byte-identical at release

## Signal integrity

- [ ] Signals use confirmed bars (`barstate.isconfirmed`)
- [ ] No duplicate entry while a position is open
- [ ] Long and short logic are symmetric
- [ ] No `request.security()` lower-timeframe calls
- [ ] No `alertcondition` or `alert()` calls
- [ ] No broker/API/webhook calls

## Risk and execution

- [ ] Stop is set to 2.0x ATR at the moment of entry
- [ ] Target is set to 2.5x ATR at the moment of entry
- [ ] Max-hold closes the position after 3 bars
- [ ] Cooldown blocks re-entry for 1 bar after a closed trade
- [ ] Position size is fixed at 10 units
- [ ] No martingale / grid / recovery-multiplier behaviour

## Time filter

- [ ] New entries are blocked outside UTC hours {2, 8, 15, 18, 19, 21}

## Reproducibility

- [ ] Strategy Tester report saved to `backtests/OANDA_XAUUSD_5m/`
- [ ] Inputs documented in the run README
- [ ] Date range, feed, capital, commission assumptions recorded

## Deployment status

- [ ] Research approval
- [ ] Paper forward-test approval
- [ ] Live approval requires a separate governance decision
