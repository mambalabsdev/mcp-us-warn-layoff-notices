# US WARN Layoff Notices MCP Server

[![Glama score](https://glama.ai/mcp/servers/mambalabsdev/mcp-us-warn-layoff-notices/badges/score.svg)](https://glama.ai/mcp/servers/mambalabsdev/mcp-us-warn-layoff-notices) [![MCP Registry](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fregistry.modelcontextprotocol.io%2Fv0%2Fservers%3Fsearch%3Dcom.mambabuilt%252Fmcp-us-warn-layoff-notices%26limit%3D1&query=%24.servers%5B0%5D._meta%5B%22io.modelcontextprotocol.registry%2Fofficial%22%5D.status&label=mcp%20registry&color=blue)](https://registry.modelcontextprotocol.io/v0/servers?search=com.mambabuilt/mcp-us-warn-layoff-notices&limit=1) [![npm version](https://img.shields.io/npm/v/@mambalabsdev/mcp-us-warn-layoff-notices)](https://www.npmjs.com/package/@mambalabsdev/mcp-us-warn-layoff-notices) [![npm downloads](https://img.shields.io/npm/dm/@mambalabsdev/mcp-us-warn-layoff-notices)](https://www.npmjs.com/package/@mambalabsdev/mcp-us-warn-layoff-notices) [![license](https://img.shields.io/github/license/mambalabsdev/mcp-us-warn-layoff-notices)](https://github.com/mambalabsdev/mcp-us-warn-layoff-notices/blob/main/LICENSE) [![mcpservers.org](https://img.shields.io/badge/mcpservers.org-listed-blue)](https://mcpservers.org/servers/mambalabsdev/mcp-us-warn-layoff-notices) <a href="https://serverdex.io/server/com-mambabuilt-mcp-us-warn-layoff-notices?utm_source=badge"><img src="https://serverdex.io/brand/badge.svg" alt="Us Warn Layoff Notices: listed on Serverdex" width="123" height="40" loading="lazy"></a>

An MCP server for the Mamba Labs US WARN Layoff Notices actor on Apify. State WARN layoff notices as rows.

![US WARN Layoff Notices output sample](docs/screenshots/us-warn-layoff-notices.png)

## What's Inside

- [What it does](#what-it-does)
- [Quick start](#quick-start)
- [Prerequisites](#prerequisites)
- [Example prompts](#example-prompts)
- [Tool](#tool)
- [Inputs](#inputs)
- [Pricing](#pricing)
- [Full actor documentation](#full-actor-documentation)
- [License](#license)

## What it does

Takes states, a date window, and optional company and size filters, and returns one row per WARN layoff or closure notice with company, location, employees affected, notice date, effective date, layoff type, and the state's source link.

All of the work runs on Apify. This package is a thin client that starts the actor run, waits for it, and hands back the dataset rows.

## Quick start

You need Node.js 18 or newer and an Apify account with an API token.

Add this to your Claude Desktop config (`claude_desktop_config.json`), Cursor, or any MCP client:

```json
{
  "mcpServers": {
    "mamba-us-warn-layoff-notices": {
      "command": "npx",
      "args": [
        "-y",
        "@mambalabsdev/mcp-us-warn-layoff-notices"
      ],
      "env": {
        "APIFY_TOKEN": "your-apify-token"
      }
    }
  }
}
```

Restart the client. The `search_warn_layoff_notices` tool appears.

## Prerequisites

- Node.js 18 or newer.
- An Apify API token from [console.apify.com/account/integrations](https://console.apify.com/account/integrations), set as `APIFY_TOKEN`. The server lists its tool without a token; a call needs one.

## Example prompts

- "List WARN layoff notices filed in California and Washington this month."
- "Find WARN notices from Amazon or Starbucks in the last 90 days."

## Tool

`search_warn_layoff_notices`. One tool. Example arguments:

```json
{
  "states": [
    "CA",
    "WA"
  ],
  "notice_within_days": 30,
  "max_notices_per_state": 20
}
```

## Inputs

Every buyer facing input of the actor. Omitted inputs take the actor's own defaults.

| Input | Type | Required | Description |
|---|---|---|---|
| `states` | array | no | Two letter state codes or state names: CA, CO, MD, TX, WA, or all for every covered state. A state outside this list refuses the input with a note, at no charge. |
| `notice_within_days` | number | no | Keep notices dated in the last N days, 1 to 3650. The date is the notice date, or the date the state received it where the state publishes no notice date (Washington). Leave empty for every notice the source holds. Older notices are not charged. |
| `notice_date_from` | string | no | Optional. A date as YYYY-MM-DD. When set it replaces notice_within_days. |
| `companies` | array | no | Optional. Keep only notices whose company name contains one of these words, for example Amazon or Starbucks. Case does not matter. From Clay, wrap a column in a one item list. |
| `min_employees` | number | no | Optional. Keep only notices that name at least this many affected employees in the state. Default 0 (every notice). |
| `max_notices_per_state` | number | no | Notices to return per state, newest first, 1 to 5000. |
| `only_new` | string | no | true or false (default). true returns and charges only notices this state_key has not returned before, so a scheduled run is a feed of new WARN filings. Notice keys are kept in a key-value store in your own Apify account. |
| `state_key` | string | no | Optional. Names the watch list for only_new, for example ca-tx-tech. Different keys keep separate histories. Default: default. |
| `max_charge_usd` | number | no | Optional. The run stops before a charge that would pass this amount. Summary rows are always returned. |

## Pricing

Pay per event on Apify, billed to your Apify account. Prices in USD.

| Event | Free plan | Bronze | Silver | Gold |
|---|---|---|---|---|
| `notice-row`, one notice | $0.0025 | $0.002375 | $0.00225 | $0.002125 |
| `apify-actor-start`, per run start | $0.01 | $0.01 | $0.01 | $0.01 |

Repeats, notices outside your filters, state summaries, and refused input are free. Mamba Labs pays the platform costs of the run, Apify proxy traffic included.

## Full actor documentation

[apify.com/mambalabs/us-warn-layoff-notices](https://apify.com/mambalabs/us-warn-layoff-notices)

## License

MIT. See [LICENSE](LICENSE).
