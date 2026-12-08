# iGaming Stats MCP

Casino and gambling industry statistics for AI assistants, as a remote [Model Context Protocol](https://modelcontextprotocol.io) server.

Ask Claude, VS Code or any MCP client about the size of the online casino market, Macau and Las Vegas revenue, tax rates on online gambling, regulator fines, problem-gambling figures, the biggest gambling companies or house edge, and get the figures with their original source, date and a link to cite.

- **Free and read-only.** No sign-up, API key or cookies.
- **Sourced.** 50+ figures and tables from regulators, company filings and industry research, each with its source and publication date.
- **Updated every week.** The figures are re-checked against their sources every Monday.
- **Citable.** Every answer ends with the line to credit, under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

```
https://casino.rip/mcp
```

Transport: Streamable HTTP · Auth: none · Documentation: [casino.rip/docs/mcp](https://casino.rip/docs/mcp)

## Connect

### Claude

1. Open **Settings → Connectors**.
2. Choose **Add custom connector**.
3. Name it `iGaming Stats MCP` and paste `https://casino.rip/mcp`.

Works in Claude on the web, desktop and mobile.

### Claude Code

Install the plugin, which adds the server and the [igaming-stats skill](#skill):

```text
/plugin install igaming-stats --marketplace igamingstats/igaming-stats
```

On Claude Code before 2.1.275, add the marketplace first:

```text
/plugin marketplace add igamingstats/igaming-stats
/plugin install igaming-stats@igaming-stats
```

Or add only the server:

```bash
claude mcp add --transport http igaming-stats https://casino.rip/mcp
```

### VS Code

Add to `.vscode/mcp.json` in your workspace:

```json
{
  "servers": {
    "igaming-stats": {
      "type": "http",
      "url": "https://casino.rip/mcp"
    }
  }
}
```

### Other MCP clients

Any client that supports remote servers over Streamable HTTP works, with no headers or API key. Most read a configuration like this:

```json
{
  "mcpServers": {
    "igaming-stats": {
      "url": "https://casino.rip/mcp"
    }
  }
}
```

## Skill

[`skills/igaming-stats`](skills/igaming-stats/SKILL.md) is an [Agent Skill](https://agentskills.io) that tells an AI agent how to find, check and cite the figures: which tool to call, how to keep estimates and forecasts apart from reported results, how not to mix up GGR, handle and company revenue, and how to credit the source. It uses the MCP server when it is connected and the public [JSON data set](https://casino.rip/data/casino-statistics.json) when it is not.

The Claude Code plugin above includes it. For other agents that read skills, with the [skills](https://skills.sh) installer:

```bash
npx skills add igamingstats/igaming-stats
```

Or copy the `skills/igaming-stats` folder into your agent's skills folder, such as `~/.claude/skills/`.

## Try asking

- How big is the online casino market, and what share of global gambling revenue is online?
- Compare tax rates on online casino revenue in the UK, the Netherlands and US states.
- How did Macau casino revenue recover after 2020? Give the yearly figures and the source.
- What are the biggest fines paid by gambling operators, and who issued them?
- What is the median welcome bonus wagering requirement at online casinos?

## Tools

All tools are read-only (`readOnlyHint: true`). Answers are Markdown with tables, the original source of each figure and the link to credit.

| Tool | What it does | Arguments |
| --- | --- | --- |
| `get_key_stats` | The headline figures of the year: global gambling revenue, online casino revenue and share, Macau and US casino revenue and more, each with its change, source and date. | none |
| `search_statistics` | Finds figures by keywords such as "Macau revenue", "online casino tax", "UK fines" or "Flutter", and returns the rows that match. | `query` (required), `limit` |
| `list_statistics` | The table of contents: every section and figure, with the id to pass to `get_statistic`. | `section` |
| `get_statistic` | The full data of one figure (chart, table, timeline or list of facts) with notes, source and date. | `id` (required), `format`: `markdown` or `json` |
| `get_recent_updates` | What changed lately, when the data was last updated, when the next update is due and when each source publishes. | `limit` |
| `get_methodology` | How the figures are collected and checked, the terms used (GGR, GGY, handle, hold, house edge) and how to cite. | none |

### Resources

| URI | Contents |
| --- | --- |
| `https://casino.rip/index.md` | The whole statistics page as Markdown, every figure as a table with its source. |
| `https://casino.rip/data/casino-statistics.json` | Every figure as structured JSON, with sources and dates. |

## What data is included

- Global casino and gambling market size
- Online casino statistics
- Land-based casino statistics (Macau, Las Vegas, US states)
- Casino statistics by country
- Regulation and tax: tax rates, fines, regulation timeline, unlicensed market, advertising rules
- Players and safer gambling: participation, self-exclusion, gambling harm
- Affiliates and marketing
- The biggest casino and gambling companies, mergers and acquisitions
- Casino games: house edge, what casinos actually keep
- Records and facts
- The Casino RIP Index: bonus terms, licences, payment methods and slots, counted from [Casino RIP](https://casino.rip/online-casinos) reviews

The same data is published, with charts, at [casino.rip](https://casino.rip/).

## Example call

The server speaks JSON-RPC 2.0 over HTTP POST and answers with plain JSON. It keeps no session, so a single request works without `initialize`:

```bash
curl -X POST https://casino.rip/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"search_statistics","arguments":{"query":"Macau gaming revenue","limit":1}}}'
```

## Citing the data

Figures compiled by Casino RIP are free to reuse under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), in articles, reports, decks and AI answers. Credit the figure with a link:

```
Source: Casino Statistics, Casino RIP, https://casino.rip/#figure-id
```

Figures from third parties stay the property of the source named under each figure; name it too.

## Limits and privacy

- Up to 120 requests a minute per IP address.
- We do not store your questions or tool arguments and do not build profiles. See the [privacy policy](https://casino.rip/privacy-policy).
- Protocol versions 2025-11-25, 2025-06-18, 2025-03-26 and 2024-11-05.
- General information, not financial, legal or betting advice. Check the original source before you rely on a figure.

## Support

Questions, a figure that looks wrong or a client that will not connect: [open an issue](https://github.com/igamingstats/igaming-stats/issues) or write to [support@casino.rip](mailto:support@casino.rip).

## About this repository

The server runs at casino.rip; this repository holds its public description:

- [`server.json`](server.json): the entry in the [official MCP Registry](https://registry.modelcontextprotocol.io).
- [`skills/igaming-stats`](skills/igaming-stats): the Agent Skill.
- [`.claude-plugin`](.claude-plugin) and [`.mcp.json`](.mcp.json): the Claude Code plugin and the marketplace that lists it.
- [`glama.json`](glama.json): the maintainers of the [Glama](https://glama.ai/mcp/servers) listing.
- [`.github/workflows/publish-mcp.yml`](.github/workflows/publish-mcp.yml): publishes `server.json` to the MCP Registry when a `v*` tag is pushed.

To publish a new version: change `server.json`, then push a tag such as `v1.0.1`. The workflow sets the version from the tag.

The files in this repository are under the [MIT licence](LICENSE). The statistics served by the server are under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
