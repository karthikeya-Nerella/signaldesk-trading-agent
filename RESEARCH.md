# Similar innovations & roadmap

Comparable open-source projects in AI trading, and what SignalDesk can learn from each. Ideas only — no code copied from these projects.

## TradingAgents (TauricResearch)
Multi-agent LLM framework that mirrors a trading firm: fundamentals, sentiment, news, and technical analysts report; bull and bear researchers debate; a trader proposes; risk management and a portfolio manager approve or reject.

**Borrow for SignalDesk v2:** show a bull case vs bear case for every buy suggestion, plus a risk-manager verdict, instead of a single opinion.

## OpenBB
Open financial data platform (an open alternative to a Bloomberg-style terminal) connecting many free and paid data providers behind one API/SDK.

**Borrow for SignalDesk v2:** a proper data layer (prices, earnings, filings, macro) feeding the agent, instead of relying only on embedded widgets and news search.

## FinGPT (AI4Finance Foundation)
Open financial LLMs for sentiment analysis, forecasting, and financial Q&A.

**Borrow for SignalDesk v2:** sentiment scoring of headlines, earnings calls, and social posts as one signal input — never the only input.

## AI-Trader
Agent-native social trading platform where agents publish signals and paper-trade with live scoring/leaderboards.

**Borrow for SignalDesk v2:** paper-trading scorecard that publicly tracks every suggestion (entry, target, stop, outcome) so performance is honest and measurable.

## Roadmap
1. v1 (this site): live dashboard, ranked buy suggestions, calculator, news/deals/AI signals.
2. v2: scheduled agent writes a dated signals file the site reads; bull/bear debate per idea; paper-trading scorecard.
3. v3: data API layer, sentiment scoring, alerts (email/Telegram), backtests with costs, user watchlists.
