# FibAlgo

TradingView indicators, free trading calculators and trading guides. Website: [fibalgo.com](https://fibalgo.com)

> For education and analysis only. Not financial advice.

## Open-source indicators

Eight indicators and one library in Pine Script v6, under the MPL-2.0 license. The code is in [free-tradingview-indicators](https://github.com/FibAlgo/free-tradingview-indicators), and every script is also open source on TradingView:

| Script | What it does |
|---|---|
| [Risk & Reward Guardrail](https://www.tradingview.com/script/5EVLqeu6-FibAlgo-Risk-Reward-Guardrail/) | Hypothetical daily loss budget and position size, with an ATR-based risk ladder. No buy or sell signals. |
| [Wyckoff Nine Tests](https://www.tradingview.com/script/fsuwwORA-FibAlgo-Wyckoff-Nine-Tests/) | Scores Wyckoff's nine buying and nine selling tests on the chart. |
| [Wyckoff Cause and Effect Count](https://www.tradingview.com/script/XnzWnj5H-Wyckoff-Cause-and-Effect-Count-FibAlgo/) | Finds finished trading ranges and turns a range's point-and-figure count into one target band, from a near target to a far target. |
| [Closed-Candle Fib Zone Lite](https://www.tradingview.com/script/NgUIOUIH-FibAlgo-Closed-Candle-Fib-Zone-Lite/) | Draws Fibonacci levels on the latest confirmed swing and marks each closed candle as Inside, or as Beyond when it closes past the start of the swing. |
| [Measured Move & Fibonacci Extension Zones](https://www.tradingview.com/script/Ehi8E9aQ-Measured-Move-Fibonacci-Extension-Zones-FibAlgo/) | From three confirmed swing points, shades a zone only where the AB=CD move and a Fibonacci extension meet at an older swing. Otherwise it draws one AB=CD line. These are measurements, not forecasts. |
| [Previous Day and Week High-Low Outcome Record](https://www.tradingview.com/script/FYIHt6Ta-Previous-Day-and-Week-High-Low-Outcome-Record-FibAlgo/) | Records whether price swept or broke the previous day's and week's high and low, judged by the period's close. |
| [ICT Session Killzones & Sweep Outcome Record](https://www.tradingview.com/script/vfbJz2cM-ICT-Session-Killzones-Sweep-Outcome-Record-FibAlgo/) | Draws the Asia, London and New York killzones. Counts how often London swept Asia's high or low and New York swept London's and, when only one side was swept, how often the session closed back inside the range. |
| [Event Stats: Up-Rate After Events vs Base Rate](https://www.tradingview.com/script/XTglp3NU-Event-Stats-Up-Rate-After-Events-vs-Base-Rate-History-Only/) | Counts how often a chosen chart event occurred and what price did afterwards, next to the figure for all bars. History only, not a forecast. |
| [ClosedBarFib](https://www.tradingview.com/script/q6l3c7Mr-ClosedBarFib/) (library) | Helper functions for Fibonacci levels on closed bars. |

## Free and paid indicators

- **Free:** 35 indicators and one Pine Script library, public on TradingView. A [free FibAlgo account](https://fibalgo.com/signup?plan=basic&utm_source=github&utm_medium=referral&utm_campaign=readme&utm_content=profile) opens them from [our library](https://fibalgo.com/library). Two more, ICT Session Killzones & Sweep Outcome Record and Event Stats, are on TradingView only.
- **Paid:** six more indicators, included in the Ultimate and Lifetime plans. We recommend a paid TradingView plan (Essential or higher) for them. [See prices](https://fibalgo.com/#pricing).

## Free calculators

They run in your browser and need no account.

| Calculator | What it works out | Other languages |
|---|---|---|
| [Lot size and position size](https://fibalgo.com/tools/position-size-calculator) | Lots and units for your balance, risk and stop loss. USD accounts only. | [DE](https://fibalgo.com/de/tools/position-size-calculator) · [ES](https://fibalgo.com/es/tools/position-size-calculator) · [FR](https://fibalgo.com/fr/tools/position-size-calculator) · [IT](https://fibalgo.com/it/tools/position-size-calculator) · [PL](https://fibalgo.com/pl/tools/position-size-calculator) · [RO](https://fibalgo.com/ro/tools/position-size-calculator) · [TR](https://fibalgo.com/tr/tools/position-size-calculator) · [AR](https://fibalgo.com/ar/tools/position-size-calculator) · [VI](https://fibalgo.com/vi/tools/position-size-calculator) · [ID](https://fibalgo.com/id/tools/position-size-calculator) |
| [Gold lot size and pip value (XAUUSD)](https://fibalgo.com/tools/gold-lot-size-calculator) | Gold lots from your stop distance, or the pip value of a lot size you already have. USD accounts only. | English only |
| [Risk/reward and expectancy](https://fibalgo.com/tools/risk-reward-calculator) | Expected R per trade, break-even win rate and losing streaks. | [DE](https://fibalgo.com/de/tools/risk-reward-calculator) · [ES](https://fibalgo.com/es/tools/risk-reward-calculator) · [FR](https://fibalgo.com/fr/tools/risk-reward-calculator) · [IT](https://fibalgo.com/it/tools/risk-reward-calculator) · [PL](https://fibalgo.com/pl/tools/risk-reward-calculator) · [RO](https://fibalgo.com/ro/tools/risk-reward-calculator) · [TR](https://fibalgo.com/tr/tools/risk-reward-calculator) · [AR](https://fibalgo.com/ar/tools/risk-reward-calculator) · [VI](https://fibalgo.com/vi/tools/risk-reward-calculator) · [ID](https://fibalgo.com/id/tools/risk-reward-calculator) |
| [Fibonacci retracement](https://fibalgo.com/tools/fibonacci-retracement-calculator) | Retracement levels and extension targets from a swing high and low. | [DE](https://fibalgo.com/de/tools/fibonacci-retracement-calculator) · [ES](https://fibalgo.com/es/tools/fibonacci-retracement-calculator) · [FR](https://fibalgo.com/fr/tools/fibonacci-retracement-calculator) · [IT](https://fibalgo.com/it/tools/fibonacci-retracement-calculator) · [PL](https://fibalgo.com/pl/tools/fibonacci-retracement-calculator) · [RO](https://fibalgo.com/ro/tools/fibonacci-retracement-calculator) · [TR](https://fibalgo.com/tr/tools/fibonacci-retracement-calculator) · [AR](https://fibalgo.com/ar/tools/fibonacci-retracement-calculator) · [VI](https://fibalgo.com/vi/tools/fibonacci-retracement-calculator) · [ID](https://fibalgo.com/id/tools/fibonacci-retracement-calculator) |
| [Prop firm drawdown](https://fibalgo.com/tools/prop-firm-drawdown-calculator) | Daily loss and maximum drawdown limits in dollars, and how many full-risk losses fit inside them. | [DE](https://fibalgo.com/de/tools/prop-firm-drawdown-calculator) · [ES](https://fibalgo.com/es/tools/prop-firm-drawdown-calculator) · [FR](https://fibalgo.com/fr/tools/prop-firm-drawdown-calculator) · [IT](https://fibalgo.com/it/tools/prop-firm-drawdown-calculator) · [PL](https://fibalgo.com/pl/tools/prop-firm-drawdown-calculator) · [RO](https://fibalgo.com/ro/tools/prop-firm-drawdown-calculator) · [TR](https://fibalgo.com/tr/tools/prop-firm-drawdown-calculator) · [AR](https://fibalgo.com/ar/tools/prop-firm-drawdown-calculator) · [VI](https://fibalgo.com/vi/tools/prop-firm-drawdown-calculator) · [ID](https://fibalgo.com/id/tools/prop-firm-drawdown-calculator) |
| [Forex market hours](https://fibalgo.com/tools/trading-sessions-killzones) | Trading sessions and ICT killzones in your local time, and which ones are open now. | [DE](https://fibalgo.com/de/tools/trading-sessions-killzones) · [ES](https://fibalgo.com/es/tools/trading-sessions-killzones) · [FR](https://fibalgo.com/fr/tools/trading-sessions-killzones) · [IT](https://fibalgo.com/it/tools/trading-sessions-killzones) · [PL](https://fibalgo.com/pl/tools/trading-sessions-killzones) · [RO](https://fibalgo.com/ro/tools/trading-sessions-killzones) · [TR](https://fibalgo.com/tr/tools/trading-sessions-killzones) · [AR](https://fibalgo.com/ar/tools/trading-sessions-killzones) · [VI](https://fibalgo.com/vi/tools/trading-sessions-killzones) · [ID](https://fibalgo.com/id/tools/trading-sessions-killzones) |

You can put the lot size and risk/reward calculators on your own website: open the calculator and use its **Embed** button. The embedded versions are in English, German, Polish, Spanish, French, Italian and Arabic.

## Guides

- [Fibonacci trading strategy: entries, stops and targets](https://fibalgo.com/education/fibonacci-trading-strategy-complete-guide)
- [BOS, CHoCH and market structure shift](https://fibalgo.com/education/market-structure-shift)
- [All guides](https://fibalgo.com/education)

## Official accounts and help

- Our accounts on TradingView, Telegram and social media: [fibalgo.com/official-channels](https://fibalgo.com/official-channels). Check that list before you trust an account that uses our name.
- On Telegram we never write to you first, never ask for a payment, a password or a sign-in code, and have no signals group.
- Questions about your account or an indicator: [fibalgo.com/help](https://fibalgo.com/help)
