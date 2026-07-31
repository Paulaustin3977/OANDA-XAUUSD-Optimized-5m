# OANDA XAUUSD Optimized 5m — Specification

## Identity

- Component: OANDA XAUUSD Optimized 5m
- Platform: TradingView
- Language: Pine Script v6
- Initial release: v1.0
- Primary symbol: XAUUSD (OANDA feed)
- Entry timeframe: 5 minutes
- Classification: Research Strategy (paper / Strategy Tester)

## Purpose

Provide a controlled and explainable 5-minute XAUUSD research strategy
backed by a frozen optimization scan on OANDA practice data. The strategy
is intentionally restrained to selected UTC hours selected by the
research scan, with an ATR-based bracket and a deterministic max-hold
rule.

## Entry model

Long entries require:

1. M5 EMA 9 crossing above EMA 18, OR
2. EMA 9 above EMA 18, close above EMA 9, close above BB middle 20,
   RSI 14 strictly between 45 and 70.

Short entries use the inverse conditions.

Signals are evaluated only on a confirmed 5-minute bar (completely
closed) with a one-bar cooldown after every closed trade.

## Risk controls

- ATR-based stop (2.0x ATR)
- ATR-based take-profit (2.5x ATR)
- Maximum hold: 3 completed 5-minute bars
- Cooldown: 1 bar after every closed trade
- Fixed size: 10 units
- No pyramiding (`pyramiding = 0`)
- One-position mode (`strategy.entry` with explicit `from_entry` ids)

## Time filter

Only the following UTC hours are eligible for new entries:

- 02, 08, 15, 18, 19, 21

All other hours are blocked at the signal layer.

## Prohibited methods

- Martingale
- Grid averaging
- Recovery multipliers
- Live broker connectivity (no `request.security` to lower timeframes)
- Webhook or alert-driven live orders
- Position sizing based on account equity

## Initial exit model

- Stop: 2.0x ATR bracket
- Target: 2.5x ATR bracket
- Max hold: 3 bars (forcibly close)
- No partial close in v1.0
- No trailing stop in v1.0

## Approval status

v1.0 is approved for TradingView Strategy Tester simulation and paper
forward testing only. It is not approved for live-money trading.
