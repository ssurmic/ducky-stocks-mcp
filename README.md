[![Ducky Stocks — AI-native US equity research](https://duckystocks.ai/og-ducky-scout-en-v1.png)](https://duckystocks.ai/en/)

# Ducky Stocks MCP (`duckystocks.ai`)

**The AI-native intelligence layer for US stocks — built for humans and AI agents.**

Official remote MCP manifest and Gemini CLI extension for **Ducky Stocks** (`https://duckystocks.ai`). Instead of stopping at basic price quotes, Ducky Stocks connects live US regulatory filings, smart-money insider networks, institutional 13F shifts, US Congress & executive-branch OGE disclosures, options positioning, FINRA dark-pool flow, market sentiment, natural-language alert rules, and timestamped financial influencer takes into one open-access workspace and remote Streamable HTTP MCP server.

All public research pages, Markdown mirrors (`index.md`), and the public research MCP mode are **open access with zero paywall and no API key required**. Every figure links straight back to its official SEC filing, congressional disclosure, or exact video/post timestamp. **More public signal layers and agent workflows are incoming.**

---

## Remote MCP Endpoints

| Mode | Endpoint URL | What It Unlocks |
| :--- | :--- | :--- |
| **Public Research (Keyless)** | `https://api.duckystocks.ai/mcp?profile=research` | Zero login / zero API key. Compact discovery surface optimized for light context usage across Form 4 insiders, 13Fs, Congress/OGE, options walls, dark pool, market mood, and financial influencer takes. |
| **Full OAuth Endpoint** | `https://api.duckystocks.ai/mcp` | Full toolset + optional OAuth sign-in for personal watchlist sync, following specific executives/politicians/funds, holdings conflict checks, and saving 24/7 Signal Studio alerts. |
| **Gemini Profile** | `https://api.duckystocks.ai/mcp?profile=gemini` | Gemini-compatible schema profile with interactive MCP App views. |

- **Developer Docs & Interactive Playground:** [duckystocks.ai/en/developers/](https://duckystocks.ai/en/developers/)
- **MCP Setup & Comparison Guide:** [duckystocks.ai/en/stock-market-mcp-server/](https://duckystocks.ai/en/stock-market-mcp-server/)
- **Live Insider Feed & Filters:** [duckystocks.ai/en/insiders/](https://duckystocks.ai/en/insiders/)
- **Machine-Readable Discovery:** [`/.well-known/mcp.json`](https://duckystocks.ai/.well-known/mcp.json) · [`/llms.txt`](https://duckystocks.ai/llms.txt) · [`/llms-full.txt`](https://duckystocks.ai/llms-full.txt) · [`/skill.md`](https://duckystocks.ai/skill.md)

---

## What's New & What You Can Build With It

### 1. SEC Form 4 Insiders — Beyond Raw Filing Tables
- **Open-market buys vs. Rule 10b5-1 plans:** Automatically separates discretionary cash buys from pre-scheduled 10b5-1 plans and shows Form 144 notices of proposed sale on the same timeline.
- **Post-buy follow-through:** Immediately see whether an insider kept holding (`No sales since`) or sold shares later.
- **Multi-board director connections:** Explore executives who serve on multiple public company boards (`2+ boards`) and cross-check related filings across companies.
- **Filter by insider (Web + MCP):** Screen for active buyers, multi-board directors, stocks trading below recent insider buy cost, and open-market buys only — then convert any filter into a live alert.

### 2. US Congress & Executive Branch (OGE) Disclosures — More Incoming
- Tracks US House PTR, Senate STOCK Act, cabinet, and Federal Reserve disclosures with both **trade date and filing date** so disclosure lag is transparent, linked straight to official source filings.
- Additional regulatory and public-disclosure data layers are actively in development.

### 3. 78 Institutional 13F Superinvestors & Corporate Filers
- Follow quarterly SEC Form 13F-HR position changes (new, added, reduced, sold out) alongside major corporate equity filers and SC 13D/13G stake filings.

### 4. Options Positioning, Dark Pool & Multi-Stock Side-by-Side Compare
- Pull **Call/Put open-interest & gamma walls**, **Gamma Flip**, **Max Pain**, implied move, and **IV vs. HV**.
- Check daily **FINRA off-exchange dark-pool short ratios**, 5-year valuation percentiles, 50/200-day moving-average distance, and RSI(14).
- Compare up to 5 peer stocks side-by-side in a single tool call (`compare_tickers`).

### 5. Interactive MCP Apps (Rich Visual Cockpits Inside Chat)
In MCP App-enabled clients, Ducky Stocks renders interactive visual views directly inside your conversation:
- **Stock Cockpit:** Interactive candlestick chart overlaid with dated Form 4 insider trades, Congress disclosures, financial influencer markers, and key options levels.
- **Market Pulse:** 6-level Market Mood (`Greedy` / `Calm` / `Cautious` / `Tense` / `Fearful` / `Panicked`), USD funding liquidity, upcoming earnings/macro calendar, and oversold screens.
- **Signal Studio:** Natural-language rule builder, multi-year historical preview cards, and alert management.
- **Influencer Radar:** Cross-influencer bull vs. bear consensus, stance flips, and timestamped source links.

### 6. Bilingual Financial Influencer Intelligence (YouTube & X)
- Tracks English and Chinese YouTube videos, livestreams, and X posts with reviewed bull/bear summaries, recorded stance flips, related stock mentions, and direct links to the exact video second or original post.
- Zero win-rate leaderboards or hype — built strictly for verifiable attribution.

### 7. Signal Studio Natural-Language Alerts & Personal Account Sync
- Write screening or alert conditions in plain English or Chinese (combining insider buys, RSI, moving averages, options IV vs. HV, or Market Mood) and preview multi-year historical outcomes (up to 5 years, showing sample sizes, drawdowns, and losing outcomes) before turning on email, web, or iOS notifications.
- Connect via OAuth to sync your watchlist, follow specific insiders/politicians/funds, and run portfolio conflict checks against recent insider sales or opposing influencer stance flips.

---

## Quick Setup Across AI Clients

**Claude Code (keyless public research):**
```bash
claude mcp add --transport http ducky https://api.duckystocks.ai/mcp?profile=research
```

**Gemini CLI:**
```bash
gemini extensions install https://github.com/ssurmic/ducky-stocks-mcp
```

**Cursor / Visual Studio Code / MCP JSON:**
```json
{
  "mcpServers": {
    "ducky": {
      "url": "https://api.duckystocks.ai/mcp?profile=research"
    }
  }
}
```

- **Claude (Web / Desktop / Mobile):** Add custom remote MCP connector `https://api.duckystocks.ai/mcp`
- **ChatGPT:** Connect remote MCP `https://api.duckystocks.ai/mcp` (official ChatGPT App / Plugin submission currently in review)
- **Codex / Grok / Direct Web Fetch:** Append `index.md` to any stock, insider, fund, or politician URL on `duckystocks.ai` (for example `https://duckystocks.ai/en/stocks/nvda/index.md`)

Full copy-paste configs and live interactive playground: **[duckystocks.ai/en/developers/](https://duckystocks.ai/en/developers/)**

---

## Example Prompts to Try Right Away

1. **Insider Buy + Post-Buy Follow-Through:**
   > "Show open-market SEC Form 4 insider buys for HOOD over the last 90 days excluding 10b5-1 plans, check whether the insiders sold afterward, and include direct SEC links."
2. **Multi-Stock Peer Comparison:**
   > "Compare NVDA, AVGO, and AMD side-by-side: valuation percentiles, FINRA dark-pool short ratio, options Call/Put walls, and recent 13F institutional moves."
3. **Cross-Layer Smart Money Check:**
   > "For ORCL, pull recent insider filings, top 13F fund changes, Congress/OGE trades, and opposing bullish vs. bearish financial influencer takes with exact video timestamps."
4. **Market Mood & Oversold Scan:**
   > "Give me today's US Market Mood, USD funding liquidity backdrop, upcoming earnings catalysts, and the most oversold large-cap stocks with recent open-market insider buying."
5. **Natural-Language Signal Studio Preview:**
   > "Run an unsaved historical preview for US stocks with non-10b5-1 open-market insider buys while daily RSI is below 35, and show sample sizes, drawdowns, and losing outcomes."

---

## Disclaimer

Public market data, regulatory disclosures, and attributed commentary for informational research only — not investment advice. Ducky Stocks does not connect to a brokerage or place orders.
