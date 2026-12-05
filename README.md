# CryptoETF MCP — spot crypto ETF flows for AI agents

[![npm](https://img.shields.io/npm/v/@zerosix-studio/cryptoetf-mcp?color=cb3837&logo=npm)](https://www.npmjs.com/package/@zerosix-studio/cryptoetf-mcp)
[![npm downloads](https://img.shields.io/npm/dm/@zerosix-studio/cryptoetf-mcp?color=cb3837)](https://www.npmjs.com/package/@zerosix-studio/cryptoetf-mcp)
[![MCP Registry](https://img.shields.io/badge/MCP%20Registry-io.github.sly13%2Fcryptoetf-5b6cff)](https://registry.modelcontextprotocol.io)

The [Model Context Protocol](https://modelcontextprotocol.io) surface of
[cryptoetf.today](https://cryptoetf.today): daily net flows for every US-listed
spot crypto ETF complex and every fund in it, fund AUM, the CEFI sentiment index, live coin prices,
stablecoins and tokenized real-world assets (treasuries, gold, stocks, credit) — for
Claude, Cursor, Codex, Gemini CLI and any other MCP-capable agent.

Seventeen assets: **BTC, ETH, SOL, XRP, HYPE, DOGE, LINK, AVAX, HBAR, LTC, BNB,
DOT, SUI, NEAR, TRX, ZEC, INJ**. Flow figures are net USD millions, sourced from the issuers' own
daily reports; for the twelve smaller complexes there is no market-wide
aggregator, so the numbers are computed from each issuer's fund pages.

**You probably don't need to install anything.** The server is hosted, and every
client that speaks remote MCP can reach it directly:

```
https://mcp.cryptoetf.today/mcp     Streamable HTTP · JSON-RPC 2.0
```

No API key, no account — the endpoint is open.

## Setup per client

**Claude Code** — one command, no restart:

```bash
claude mcp add --transport http cryptoetf https://mcp.cryptoetf.today/mcp
```

**Cursor** — `.cursor/mcp.json` (project) or `~/.cursor/mcp.json` (global):

```json
{
  "mcpServers": {
    "cryptoetf": { "url": "https://mcp.cryptoetf.today/mcp" }
  }
}
```

**Claude Desktop and other stdio-only clients** — this package is the bridge.
`claude_desktop_config.json`, then restart the app fully:

```json
{
  "mcpServers": {
    "cryptoetf": {
      "command": "npx",
      "args": ["-y", "@zerosix-studio/cryptoetf-mcp"]
    }
  }
}
```

Nothing to install by hand: `npx` fetches the package on first run. It has zero
dependencies and simply forwards JSON-RPC between stdin/stdout and the hosted
endpoint.

## Tools

| Tool | What it returns |
|---|---|
| `get_flows_summary` | Latest-day net flow for all 17 assets, with the date each figure belongs to |
| `get_asset_flows` | Daily net flow history for one asset over the last 30 days |
| `get_fund_flows` | The same 30 days for one asset, fund by fund (IBIT, FBTC, ETHA…), with ticker and issuer |
| `get_funds` | Fund directory: issuer, fee, listing date, current net assets (AUM) and coins held |
| `get_weekly_analytics` | 7-day totals per asset: net flow, average day, positive/negative day counts |
| `get_wsmi_index` | Wall Street Money Index (0–100) across spot ETFs (50%), stablecoins (30%) and tokenized assets (20%), with each channel's index and the last 30 days |
| `get_cefi_index` | Composite CEFI index (0–100, 50 = zero net flow) with its flow, trend and breadth components |
| `get_prices` | Spot price and 24h change for every tracked asset |
| `get_etf_holdings` | Coins held by the US spot ETFs of each asset, reported or estimated, as a share of circulating supply, with 7- and 30-day changes |
| `get_btc_etf_vs_miners` | Weekly net creations of spot Bitcoin ETFs in BTC against bitcoin mined over the same days, and their ratio |
| `get_issuer_revenue` | Sponsor fee revenue of every fund and issuer: net assets times the fee charged today, with fee waivers applied |
| `get_staking` | Staking in each fund from SEC filings: status, share staked, net yield, providers and how rewards are paid |
| `get_cost_basis` | Average entry price of ETF holders per asset, unrealised P&L and days in a row above or below entry |
| `get_stablecoins` | Stablecoins: circulating supply, USD value and 7/30-day net flows per coin, totals per chain, and total value per day for the last 30 days |
| `get_rwa_overview` | Tokenized real-world assets by segment (treasuries, gold, stocks, credit…): value, 1/7/30-day flows, top issuers and biggest movers |
| `get_rwa_flows` | Daily net flow of tokenized assets by segment, with mint and burn, up to the last 30 days |
| `get_rwa_products` | The 25 largest tokenized products, optionally for one segment or issuer: value, flows, holders and chains |

ETF flows are net US$ millions; stablecoin and RWA amounts are whole US dollars.
History reaches back 30 days, in the tools and in the free tier of the
[REST API](https://cryptoetf.today/en/api) alike. Longer history is on
[cryptoetf.today](https://cryptoetf.today).

## Ask it things like

- "What are today's crypto ETF flows?"
- "Compare BTC and ETH ETF flows over the past month"
- "Which asset had the strongest week of inflows?"
- "Is the CEFI index bullish right now?"
- "How much USDT and USDC is in circulation, and is it growing?"
- "Which tokenized treasury funds are the largest?"

## Configuration

| Variable | Default | Purpose |
|---|---|---|
| `CRYPTOETF_MCP_URL` | `https://mcp.cryptoetf.today/mcp` | Point the bridge at another endpoint |
| `CRYPTOETF_API_KEY` | — | Sent as `Authorization: Bearer …` when set; the public endpoint does not need it |

Requires Node.js 18 or newer.

## Data and limits

Flow data is updated every business day as issuers publish. Figures are
informational — this is market data, not investment advice.

- Website: [cryptoetf.today](https://cryptoetf.today)
- REST API and MCP docs: [cryptoetf.today/en/api](https://cryptoetf.today/en/api)

## Privacy Policy

Full policy: [cryptoetf.today/en/privacy](https://cryptoetf.today/en/privacy).

**What is collected.** The bridge forwards your JSON-RPC requests to
`https://mcp.cryptoetf.today/mcp` and returns the responses. The only
request data that leaves your machine is the tool name and its arguments (an
asset ticker, at most). Conversation content, files and credentials are never
read or transmitted.

**How it is used and stored.** The server logs the standard request metadata of
any web service — IP address, timestamp, endpoint — and keeps a per-IP counter
in Redis to enforce the 60 requests/minute rate limit. Logs are retained for 30
days and are used only to operate and protect the service.

**Third-party sharing.** None. Request data is not sold, shared or passed to any
third party. The service is operated by us and calls only our own API.

**Retention.** Rate-limit counters expire within a minute; request logs within
30 days. No user accounts and no personal profiles exist — the endpoint is open
and unauthenticated.

**Contact.** [github.com/zerosix-studio/cryptoetf-mcp/issues](https://github.com/zerosix-studio/cryptoetf-mcp/issues)
or the contact form at [cryptoetf.today](https://cryptoetf.today).

## Releasing

Bump the version in `package.json`, then tag the commit:

```bash
git tag v1.0.4 && git push --tags
```

The `Publish to npm` workflow runs the bridge against the live server, skips
the publish if that version is already in the registry, and otherwise pushes it
with provenance — the npm page then links back to the exact workflow run and
commit the tarball was built from.

MIT licensed.
