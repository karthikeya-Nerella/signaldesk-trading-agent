# SignalDesk — AI Trading Agent

A standalone website for a near-realtime US market research agent. It brings together market news, trends, upcoming deals, AI signals, live charts, and ranked stock suggestions.

## What it does

- Live ticker tape and charts for a default AI/tech watchlist: SPY, QQQ, NVDA, MSFT, AVGO, GOOGL, META, AMZN, CRWD, PANW, NET, TSLA
- Ranked suggestions: **Buy / Buy on dip / Watch / Avoid**
- For each buy idea: entry approach, catalyst, target, stop/invalidation, position size, and time horizon
- Deals & AI signals section
- Live market news, market overview, and US economic calendar (TradingView widgets)
- Position-size calculator based on capital and risk per trade

## Agent schedule

- Sunday evening: week-ahead earnings, deals, AI events, and macro calendar
- Weekday pre-market: futures, overnight news, earnings, deals, and the day's buy list
- Hourly during market hours: scans, with alerts only for material catalysts or entry/target/stop hits
- Weekday close: recap, honest scorecard of prior ideas, and tomorrow's list

## Run / deploy

This is a single static site. Open `index.html` in a browser, or deploy the folder to any static host:

- GitHub Pages: push this repo, then Settings → Pages → deploy from the `main` branch root
- Netlify Drop: drag the folder onto Netlify Drop
- Vercel: import the GitHub repo as a static project

Live charts/news load from TradingView, so an internet connection is required.

## Similar innovations studied

See [RESEARCH.md](RESEARCH.md) for comparable open-source projects (TradingAgents, OpenBB, FinGPT, AI-Trader) and the roadmap ideas borrowed from them: multi-agent bull/bear debate, a clean data layer, sentiment scoring, paper-trading scorecards, and decision logs.

## Disclaimer

Research dashboard only. It does not place trades and does not guarantee returns. Prices and news can be delayed; verify live quotes with your broker before acting. Investing involves risk, including loss of principal. This is not personalized financial advice.
