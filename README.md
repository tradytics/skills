# Tradytics for Claude

Live stock quotes, OHLCV bars, OPRA option chains, options flow, dark pool flow and levels, dealer exposure, stock perpetuals, Crowd positioning, fundamentals, SEC filings, tracked hedge fund and Congress portfolios, the AI Trading Arena, and Kalshi/Polymarket odds, from Tradytics. Connects Claude to the hosted Tradytics MCP server with OAuth sign-in and a market-research skill.

## Notice

Not investment advice. Signals and AI answers are for information only. Every subscriber gets the same signals, Free a day late. They are not a recommendation to buy, sell or hold anything, and they don't account for your finances or goals. Options carry risk; trade only what you can afford to lose.

Tradytics is not paid by any third party to promote anything, including the stocks and ETFs it covers. Tradytics holds no positions in those stocks and ETFs. The Tradytics AI Fund and AI Trading Arena are simulated model portfolios, so their positions are simulated, not real holdings. Tradytics staff may hold or trade securities discussed in research.

## Install

In Claude, add **Tradytics** from the plugin directory. In Claude Code:

```text
/plugin marketplace add tradytics/skills
/plugin install tradytics@tradytics
```

## Use it

Ask in plain words: what today's options flow says about NVDA, where SPY's gamma walls and flip sit, the intraday dark pool flow and key levels in AAPL, who reports earnings this week, or what tracked hedge funds and verified Crowd traders are positioned in. Claude answers from the Tradytics MCP connector's tools.

| Piece | What it does |
| --- | --- |
| [Connector](.mcp.json) | The hosted Tradytics MCP server (https://tradytics.com/mcp), authenticated via OAuth |
| [Skill](skills/tradytics/SKILL.md) | Tool routing, market data conventions, and field reference files |

## Data and privacy

The connector sends the tickers, dates, and filters of each request to tradytics.com over HTTPS and returns read-only market data. You sign in through Tradytics' OAuth consent page and can review or revoke access at any time on your [account connections page](https://tradytics.com/developer/keys). Full developer documentation is available at https://tradytics.com/docs. [Privacy policy](https://tradytics.com/privacy-policy).
