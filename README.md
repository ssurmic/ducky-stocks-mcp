# Ducky Stocks MCP (`duckystocks.ai`)

Official Gemini CLI extension & remote MCP manifest for **Ducky Stocks** (`https://duckystocks.ai`) — an AI-native US stock research platform and remote Streamable HTTP MCP server uniting near-real-time SEC Form 4 insider buys (separating open-market purchases from Rule 10b5-1 plans, with post-buy holding checks and shared board connections), US Congress & executive-branch OGE disclosures, 78 institutional 13F portfolios, options Call/Put walls, FINRA dark-pool short volume, Market Mood, Signal Studio historical previews, and timestamped English & Chinese financial influencer takes. More data layers are incoming.

- **Keyless Public Research Endpoint (no login or API key):** `https://api.duckystocks.ai/mcp?profile=research`
- **Full Remote MCP Endpoint (Streamable HTTP + OAuth):** `https://api.duckystocks.ai/mcp`
- **Gemini Profile Endpoint:** `https://api.duckystocks.ai/mcp?profile=gemini`
- **Developer Docs & Interactive Playground:** [duckystocks.ai/en/developers/](https://duckystocks.ai/en/developers/)
- **MCP Setup & Comparison Guide:** [duckystocks.ai/en/stock-market-mcp-server/](https://duckystocks.ai/en/stock-market-mcp-server/)
- **Machine-Readable Guides:** [`llms.txt`](https://duckystocks.ai/llms.txt) · [`llms-full.txt`](https://duckystocks.ai/llms-full.txt) · [`skill.md`](https://duckystocks.ai/skill.md)

## Install in Gemini CLI

```bash
gemini extensions install https://github.com/ssurmic/ducky-stocks-mcp
```

## Connect from Other AI Clients

- **Claude Code:** `claude mcp add --transport http ducky https://api.duckystocks.ai/mcp?profile=research`
- **Claude (Web / Desktop / Mobile):** Add custom remote MCP connector `https://api.duckystocks.ai/mcp`
- **ChatGPT:** Connect remote MCP `https://api.duckystocks.ai/mcp` (ChatGPT App / Plugin submission in review)
- **Cursor / Visual Studio Code / Codex / Grok:** Connect via Streamable HTTP `https://api.duckystocks.ai/mcp?profile=research` or `/mcp` — copy-paste configs at [duckystocks.ai/en/developers/](https://duckystocks.ai/en/developers/)

## Disclaimer

Public market data, regulatory disclosures, and attributed commentary for research purposes only — not investment advice. Ducky Stocks does not publish financial influencer win-rate leaderboards and does not connect to a brokerage.
