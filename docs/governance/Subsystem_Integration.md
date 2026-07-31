# TradingView Subsystem Integration

## Decision

Recognise TradingView as a governed subsystem of the Austin Trading Team
research stack alongside the existing Pine Script daily-timeframe workstream
in `Paulaustin3977/ATT-Trading-Framework` and the MetaTrader 5 subsystem
recorded under `ATT_MT5_Subsystem_Integration/`.

## Scope boundary

The TradingView subsystem:

- hosts Pine Script v6 strategies and indicators used for paper research;
- stores subsystem-specific specifications, test evidence, and acceptance
  criteria;
- follows the existing ATT governance principles
  (no broker connectivity, no live execution, no decision-engine
  coupling);
- remains separate from the canonical ATE Pine release directories at
  `ATT-Trading-Framework/pine/`;
- does not modify the ATE daily-timeframe priority.

## Directory map

- `pine/` — Pine Script v6 source (development and release mirrors)
- `specifications/` — governed TradingView specifications
- `backtests/` — Strategy Tester artefacts
- `research/` — development journals and findings
- `tests/` — acceptance and regression definitions
- `docs/governance/` — governance notes and decisions

## Initial component

- Name: OANDA XAUUSD Optimized 5m
- Platform: TradingView
- Language: Pine Script v6
- Primary research market: XAUUSD (OANDA feed)
- Timeframe: 5 minutes
- Initial release: v1.0
- Status: Research only; not approved for live trading

## Relationship to ATT-Trading-Framework

The canonical ATE Pine verifier (`tools/scripts/verify_ate.py`) at
`ATT-Trading-Framework` explicitly forbids `strategy(` calls in the
indicator path. The TradingView subsystem therefore lives in its own
repository. A future v1.1 may publish an `indicator()` envelope that
passes the ATE verifier, at which point a promotional RDR can be authored.

## Governance principles

- No live order routing
- No broker connectivity
- No webhook, alert, or alertcondition-driven execution
- Frozen parameters must be reproducible from the optimization report
- Status: research only; live deployment requires a separate decision
