# Ducky Stocks MCP (`duckybot.app`)

Official remote MCP extension & registry manifest for **Ducky Stocks** — an AI-native US stock research workspace uniting SEC Form 4 insider filings (~15s detection, separating open-market cash buys from 10b5-1 plans), Congress STOCK Act trades, 13F institutional moves, options gamma/OI walls, FINRA off-exchange dark-pool short ratios, USD funding liquidity, 14-day market calendars, Signal Studio (DuckyQL), and timestamped EN/ZH financial influencer views.

- **Remote MCP Endpoint (Streamable HTTP + OAuth 2.1):** `https://api.duckybot.app/mcp`
- **Gemini Profile Endpoint:** `https://api.duckybot.app/mcp?profile=gemini`
- **Interactive MCP Apps (SEP-1865 `text/html;profile=mcp-app`):**
  - `ui://ducky/stock-cockpit-v2.html` — Candlestick signal trail, multi-stock side-by-side compare, options wall ladder, and dated signals
  - `ui://ducky/market-pulse-v2.html` — Market mood, USD liquidity, 13-indicator movers, 14-day calendar, and oversold screen
  - `ui://ducky/signal-studio-v2.html` — Signal Studio rule screens, backtests, and alert triage
  - `ui://ducky/influencer-radar-v2.html` — Cross-creator bull/bear consensus heatboard, timestamped views, and stance flips
- **Web App & Developer Docs:** [duckybot.app/en/developers/](https://duckybot.app/en/developers/)

## Install in Gemini CLI

```bash
gemini extensions install https://github.com/ssurmic/ducky-stocks-mcp
```

## Connect from Other AI Clients

- **ChatGPT:** Listed publicly in ChatGPT Plugins / Apps as **Ducky Stocks**
- **Claude:** Add custom connector `https://api.duckybot.app/mcp`
- **Cursor / VS Code / Codex / Gemini CLI:** Connect via Streamable HTTP `https://api.duckybot.app/mcp` (see [duckybot.app/en/developers/](https://duckybot.app/en/developers/) for copy-paste configs)

## Disclaimer

Public market data, regulatory disclosures, and attributed commentary for research purposes only — not investment advice.
