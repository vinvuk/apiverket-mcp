# Apiverket MCP Server
[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-vinvuk-apiverket-mcp-521a76a0/badge.svg)](https://www.tensorblock.co/mcp/servers/github-vinvuk-apiverket-mcp-521a76a0)


<!-- mcp-name: io.github.vinvuk/apiverket-mcp -->

[![npm version](https://img.shields.io/npm/v/apiverket-mcp-server.svg)](https://www.npmjs.com/package/apiverket-mcp-server)
[![Glama MCP Server](https://glama.ai/mcp/servers/vinvuk/apiverket-mcp/badge)](https://glama.ai/mcp/servers/vinvuk/apiverket-mcp)

An MCP (Model Context Protocol) server that gives AI assistants access to Swedish public data across **46 public data sources (30+ government agencies & open registries) and 280+ REST endpoints** through the [Apiverket API](https://apiverket.se) ([English overview](https://apiverket.se/en)). Works with Claude Desktop, Claude Code, Cursor, VS Code, Gemini CLI, and other MCP-compatible clients.

- **Interactive MCP setup guide:** https://apiverket.se/integrations/mcp
- **Data source catalog (46 public data sources):** https://apiverket.se/data-sources
- **Apiverket Kommun (Stockholm County municipal council documents):** https://kommun.apiverket.se/
- **OpenAPI reference & searchable endpoints:** https://apiverket.se/docs · https://apiverket.se/endpoints

## What It Does

| Tool | Purpose |
|------|---------|
| `govdata_discover` | Search and browse supported Apiverket endpoints and workflow playbooks before choosing a path |
| `govdata_query` | Call a discovered endpoint and return structured JSON with source attribution or recovery guidance |
| `govdata_account` | Inspect sanitized key mode (`test`/`live`), tier, daily usage, company-search/company-lookup quota, and reset windows |

Agents should always call `govdata_discover` before `govdata_query` instead of guessing `/v1` paths. After a `429` or when a user asks about limits, agents should call `govdata_account`.

## How Agents Should Use Apiverket

1. **Discover:** call `govdata_discover` with the user's topic, not a guessed path.
2. **Check context:** call `govdata_account` for quota, tier, and production-readiness questions.
3. **Query:** call `govdata_query` only with a supported endpoint returned by discovery.
4. **Recover:** if a request fails, follow the structured recovery guidance instead of retrying in a loop.

Discovery includes family playbooks for companies (Bolagsverket + SCB), statistics (SCB + Kolada), weather & environment (SMHI, Naturvårdsverket, SGU), transport (Trafikverket + ResRobot), geography (Lantmäteriet), jobs & skills (Arbetsförmedlingen JobTech + JobEd Connect), parliament & laws (Riksdagen, SFS, SOU), police, health, education, and culture (Libris, Riksarkivet, K-samsök).

## Quick Start

### Claude Desktop / Claude Code / Cursor

Add to `claude_desktop_config.json` or `.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "apiverket": {
      "command": "npx",
      "args": ["-y", "apiverket-mcp-server"],
      "env": {
        "GOVDATA_API_URL": "https://apiverket.se",
        "GOVDATA_API_KEY": "sk_test_demo"
      }
    }
  }
}
```

### VS Code (`.vscode/mcp.json`)

```json
{
  "servers": {
    "apiverket": {
      "type": "stdio",
      "command": "npx",
      "args": ["-y", "apiverket-mcp-server"],
      "env": {
        "GOVDATA_API_URL": "https://apiverket.se",
        "GOVDATA_API_KEY": "sk_test_demo"
      }
    }
  }
}
```

### Gemini CLI-Style MCP Config

```json
{
  "mcpServers": {
    "apiverket": {
      "command": "npx",
      "args": ["-y", "apiverket-mcp-server"],
      "env": {
        "GOVDATA_API_URL": "https://apiverket.se",
        "GOVDATA_API_KEY": "sk_test_demo"
      }
    }
  }
}
```

## Keys and Limits

| Variable | Default | Description |
|----------|---------|-------------|
| `GOVDATA_API_URL` | `https://apiverket.se` | Apiverket API base URL |
| `GOVDATA_API_KEY` | `sk_test_demo` | Sandbox key by default. Create a free `sk_live_*` key at [apiverket.se/login](https://apiverket.se/login) for live agency data. |

`sk_test_demo` returns deterministic sandbox fixtures so you can verify your MCP client setup in seconds without an account. Never present sandbox fixtures as live facts. Free live keys include 200 requests/day for personal evaluation; see [pricing & quotas](https://apiverket.se/pricing) for commercial plans.

## Company Data With Agents

Company search and company lookup have distinct roles and quotas:

1. Use `govdata_discover(query: "company")` to inspect the supported company endpoints.
2. Use `/v1/companies/search` when the user only has a company name or uncertain organisation number.
3. Cache the selected `org_number`.
4. Use `/v1/companies/{orgNumber}` for repeated enrichment and automation.
5. If company search returns `429`, stop retrying until `reset_at` (or note exhausted Free lifetime discovery credits); use lookup when org numbers are already known.

`govdata_account` reports the configured key tier, remaining company-search daily/lifetime quota, company-lookup quota, reset timestamps, and available tiers without exposing secrets. Apiverket does not expose board, officer, owner, or UBO subresource paths on the company endpoint.

## Common Family Workflows

| Family | Good first query | Agent workflow |
|--------|------------------|----------------|
| Companies | `govdata_discover(query: "company")` | Search by name once via `/v1/companies/search`, confirm match, cache `org_number`, then call `/v1/companies/{orgNumber}`. |
| Transport | `govdata_discover(query: "train departures")` | Search `/v1/transport/stations` for station signatures (`Cst`, `G`), use stop IDs for `/v1/transit/departures`, and pass `lat`/`lon`/`radius_km` for road traffic situations. |
| Weather & Energy | `govdata_discover(query: "electricity prices")` | Combine `/v1/energy/electricity/{area}` (`SE1`–`SE4`) with `/v1/weather/{city}/forecast` and `/v1/power-grid/status`. |
| Geography & Municipalities | `govdata_discover(query: "municipality population")` | Find municipality/county/place codes first; search Kolada KPIs before KPI detail calls. |
| Parliament & Law | `govdata_discover(query: "parliament documents")` | Query SFS statutes (`/v1/parliament/sfs`), SOU inquiries (`/v1/parliament/sou`), bills, members, committees, or votes. |
| Jobs, Education & Culture | `govdata_discover(query: "school search")` | Search first, then reuse returned IDs/ISBNs/codes for detail endpoints. |

## Developer Guides (English & Svenska)

- [Connect Swedish Public Data via MCP](https://apiverket.se/guides/swedish-public-data-mcp) · [Svensk guide](https://apiverket.se/sv/guider/mcp-svensk-data)
- [Swedish Company Search & Lookup API (Bolagsverket + SCB)](https://apiverket.se/guides/swedish-company-data-api) · [Svensk guide](https://apiverket.se/sv/guider/foretagsdata-api)
- [How to Get Swedish Weather Data via API (SMHI)](https://apiverket.se/guides/swedish-weather-api) · [Svensk guide](https://apiverket.se/sv/guider/vader-api)
- [SCB Statistics API Without Cell Limits](https://apiverket.se/guides/scb-statistics-api) · [Svensk guide](https://apiverket.se/sv/guider/scb-statistik-api)
- [Swedish Electricity Spot Price API (SE1–SE4)](https://apiverket.se/guides/swedish-electricity-price-api) · [Svensk guide](https://apiverket.se/sv/guider/elpris-api)
- [Trafikverket Train, Station & Traffic API](https://apiverket.se/guides/trafikverket-train-traffic-api) · [Svensk guide](https://apiverket.se/sv/guider/trafikverket-api)
- [Swedish Laws (SFS), SOU & Riksdagen API](https://apiverket.se/guides/riksdagen-sfs-law-api) · [Svensk guide](https://apiverket.se/sv/guider/riksdagen-sfs-api)
- [Municipal Council Documents & Minutes API (Apiverket Kommun)](https://apiverket.se/guides/municipal-council-documents-api) · [Svensk guide](https://apiverket.se/sv/guider/kommunala-handlingar-api)

## Tool Examples

```text
# Discover endpoints
govdata_discover(query: "electricity prices")
govdata_discover(category: "Weather & Climate")
govdata_discover(query: "train departures")
govdata_discover(query: "municipality KPI")
govdata_discover(query: "parliament sfs")

# Query data after discovery
govdata_query(endpoint: "/v1/weather/{city}", path_params: {city: "stockholm"})
govdata_query(endpoint: "/v1/energy/electricity/{area}", path_params: {area: "SE3"})
govdata_query(endpoint: "/v1/transport/trains/{station}", path_params: {station: "Cst"})
govdata_query(endpoint: "/v1/parliament/sfs", query_params: {year: "2026", limit: 5})
govdata_query(endpoint: "/v1/companies/search", query_params: {q: "volvo", limit: 10})

# Inspect tier and quota state
govdata_account()
```

## Build From Source

```bash
git clone https://github.com/vinvuk/apiverket-mcp.git
cd apiverket-mcp
npm install
npm run build
npm run smoke:client
```

## Requirements

- Node.js >= 18
- An Apiverket API key ([create free key](https://apiverket.se/login)), or `sk_test_demo` for sandbox evaluation

## License

MIT
