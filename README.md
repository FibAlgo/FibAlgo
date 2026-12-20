# FibAlgo

Closed-candle TradingView Pine Script v6 indicators, free browser trading calculators, Web Hub scanner, and structured trader education.

> Educational and analytical tools only. Not financial advice. Closed-candle scripts evaluate on confirmed bar closes rather than forming bars.

## Open-Source TradingView Indicators (Pine Script v6 · MPL-2.0)

Full source code matching our public TradingView open-source publications lives in [**FibAlgo/free-tradingview-indicators**](https://github.com/FibAlgo/free-tradingview-indicators) (latest release: [`v1.2.0`](https://github.com/FibAlgo/free-tradingview-indicators/releases/tag/v1.2.0)):

- **Event Stats: Up-Rate After Events vs Base Rate** — Descriptive history table comparing post-event `h`-bar returns (in ATR units, Wilson 95% interval) against an all-bars baseline (closed bars only; not a signal).
- **ICT Session Killzones & Sweep Outcome Record** — Asia, London, and New York killzone highs/lows with historical sweep outcome counts (closed bars only).
- **Previous Day and Week High-Low Outcome Record** — Tracks whether previous day/week high-low sweeps closed back inside or broke beyond the range.
- **Closed-Candle Fib Zone Lite** — Confirmed-swing Fibonacci zones classifying each closed candle as Inside or Beyond.
- **Measured Move & Fibonacci Extension Zones** — Projects leg C-D extension bands from three confirmed pivots (A-B-C).
- **Wyckoff Nine Tests** & **Wyckoff Cause and Effect Count** — Rule-based Wyckoff phase tests and point-and-figure range count bands.
- **Risk & Reward Guardrail** — Hypothetical daily loss budget, position sizing, and closed-bar ATR risk ladder.
- **ClosedBarFib** — Pure Pine Script v6 helper library for closed-bar Fibonacci calculations.

## Free Browser Trading Calculators

No login required to calculate; free Basic accounts unlock saved workflows and the Web Hub scanner (Gold `PAXG` and `EUR/USDT` on 15M/4H):

| Calculator | English | Localized Editions |
|---|---|---|
| Position Size Calculator | [EN](https://fibalgo.com/tools/position-size-calculator?utm_source=github&utm_medium=profile_readme&utm_campaign=kayit100_2026w52) | [ES](https://fibalgo.com/es/tools/position-size-calculator?utm_source=github&utm_medium=profile_readme&utm_campaign=kayit100_2026w52) · [PL](https://fibalgo.com/pl/tools/position-size-calculator?utm_source=github&utm_medium=profile_readme&utm_campaign=kayit100_2026w52) · [TR](https://fibalgo.com/tr/tools/position-size-calculator?utm_source=github&utm_medium=profile_readme&utm_campaign=kayit100_2026w52) · [ID](https://fibalgo.com/id/tools/position-size-calculator?utm_source=github&utm_medium=profile_readme&utm_campaign=kayit100_2026w52) · [VI](https://fibalgo.com/vi/tools/position-size-calculator?utm_source=github&utm_medium=profile_readme&utm_campaign=kayit100_2026w52) |
| Risk/Reward Calculator | [EN](https://fibalgo.com/tools/risk-reward-calculator?utm_source=github&utm_medium=profile_readme&utm_campaign=kayit100_2026w52) | [ES](https://fibalgo.com/es/tools/risk-reward-calculator?utm_source=github&utm_medium=profile_readme&utm_campaign=kayit100_2026w52) · [PL](https://fibalgo.com/pl/tools/risk-reward-calculator?utm_source=github&utm_medium=profile_readme&utm_campaign=kayit100_2026w52) · [TR](https://fibalgo.com/tr/tools/risk-reward-calculator?utm_source=github&utm_medium=profile_readme&utm_campaign=kayit100_2026w52) · [ID](https://fibalgo.com/id/tools/risk-reward-calculator?utm_source=github&utm_medium=profile_readme&utm_campaign=kayit100_2026w52) · [VI](https://fibalgo.com/vi/tools/risk-reward-calculator?utm_source=github&utm_medium=profile_readme&utm_campaign=kayit100_2026w52) |
| Fibonacci Retracement Calculator | [EN](https://fibalgo.com/tools/fibonacci-retracement-calculator?utm_source=github&utm_medium=profile_readme&utm_campaign=kayit100_2026w52) | [ES](https://fibalgo.com/es/tools/fibonacci-retracement-calculator?utm_source=github&utm_medium=profile_readme&utm_campaign=kayit100_2026w52) · [PL](https://fibalgo.com/pl/tools/fibonacci-retracement-calculator?utm_source=github&utm_medium=profile_readme&utm_campaign=kayit100_2026w52) · [TR](https://fibalgo.com/tr/tools/fibonacci-retracement-calculator?utm_source=github&utm_medium=profile_readme&utm_campaign=kayit100_2026w52) · [ID](https://fibalgo.com/id/tools/fibonacci-retracement-calculator?utm_source=github&utm_medium=profile_readme&utm_campaign=kayit100_2026w52) |
| Prop Firm Drawdown Calculator | [EN](https://fibalgo.com/tools/prop-firm-drawdown-calculator?utm_source=github&utm_medium=profile_readme&utm_campaign=kayit100_2026w52) | [ES](https://fibalgo.com/es/tools/prop-firm-drawdown-calculator?utm_source=github&utm_medium=profile_readme&utm_campaign=kayit100_2026w52) · [PL](https://fibalgo.com/pl/tools/prop-firm-drawdown-calculator?utm_source=github&utm_medium=profile_readme&utm_campaign=kayit100_2026w52) · [TR](https://fibalgo.com/tr/tools/prop-firm-drawdown-calculator?utm_source=github&utm_medium=profile_readme&utm_campaign=kayit100_2026w52) · [ID](https://fibalgo.com/id/tools/prop-firm-drawdown-calculator?utm_source=github&utm_medium=profile_readme&utm_campaign=kayit100_2026w52) · [VI](https://fibalgo.com/vi/tools/prop-firm-drawdown-calculator?utm_source=github&utm_medium=profile_readme&utm_campaign=kayit100_2026w52) |
| Trading Sessions & Killzones | [EN](https://fibalgo.com/tools/trading-sessions-killzones?utm_source=github&utm_medium=profile_readme&utm_campaign=kayit100_2026w52) | [ES](https://fibalgo.com/es/tools/trading-sessions-killzones?utm_source=github&utm_medium=profile_readme&utm_campaign=kayit100_2026w52) · [PL](https://fibalgo.com/pl/tools/trading-sessions-killzones?utm_source=github&utm_medium=profile_readme&utm_campaign=kayit100_2026w52) · [TR](https://fibalgo.com/tr/tools/trading-sessions-killzones?utm_source=github&utm_medium=profile_readme&utm_campaign=kayit100_2026w52) · [ID](https://fibalgo.com/id/tools/trading-sessions-killzones?utm_source=github&utm_medium=profile_readme&utm_campaign=kayit100_2026w52) · [VI](https://fibalgo.com/vi/tools/trading-sessions-killzones?utm_source=github&utm_medium=profile_readme&utm_campaign=kayit100_2026w52) |

## Trading Academy Guides

- **Fibonacci Trading Strategy (Entries, Stops & Targets):** [fibalgo.com/education/fibonacci-trading-strategy-complete-guide](https://fibalgo.com/education/fibonacci-trading-strategy-complete-guide?utm_source=github&utm_medium=profile_readme&utm_campaign=kayit100_2026w52)
- **BOS, CHoCH & Market Structure Shift Guide:** [fibalgo.com/education/market-structure-shift](https://fibalgo.com/education/market-structure-shift?utm_source=github&utm_medium=profile_readme&utm_campaign=kayit100_2026w52)
- **Full Trading Academy:** [fibalgo.com/education](https://fibalgo.com/education?utm_source=github&utm_medium=profile_readme&utm_campaign=kayit100_2026w52)

## Explore FibAlgo

- **Get Started (Free Basic Plan):** [fibalgo.com/start](https://fibalgo.com/start?utm_source=github&utm_medium=profile_readme&utm_campaign=kayit100_2026w52)
- **Web Hub Live Scanner:** [fibalgo.com/hub/scanner](https://fibalgo.com/hub/scanner?utm_source=github&utm_medium=profile_readme&utm_campaign=kayit100_2026w52)
- **Indicator Library:** [fibalgo.com/library](https://fibalgo.com/library?utm_source=github&utm_medium=profile_readme&utm_campaign=kayit100_2026w52)
- **Trust & Verification (Closed-Candle Proof & Refund Policy):** [fibalgo.com/trust](https://fibalgo.com/trust?utm_source=github&utm_medium=profile_readme&utm_campaign=kayit100_2026w52)
- **Official TradingView Profile:** [tradingview.com/u/FibAlgo](https://www.tradingview.com/u/FibAlgo/)
