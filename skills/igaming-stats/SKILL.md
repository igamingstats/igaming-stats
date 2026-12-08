---
name: igaming-stats
description: Find, check and cite casino and gambling industry statistics with their sources. Covers global gambling revenue (GGR), online casino and sports betting, Macau, Las Vegas and other casino markets, figures by country, gambling tax and regulation, regulator fines, players and safer gambling, affiliates, the biggest gambling companies, house edge and RTP. Use when writing or fact-checking an article, report, deck or answer about the gambling or iGaming industry that needs numbers.
license: MIT
---

# iGaming Stats

Sourced statistics on the casino and gambling industry, compiled by Casino RIP and re-checked every week. Every figure carries its original source, the date that source published it and, where it applies, a label saying it is an estimate, a forecast or Casino RIP's own data.

## Get the data

Use the first of these that works:

1. **iGaming Stats MCP server** at `https://casino.rip/mcp`. If its tools (`search_statistics`, `get_statistic` and others) are available, use them. They are free and need no key.
2. **The JSON data set** at `https://casino.rip/data/casino-statistics.json`. Fetch it once and read the figures from it. Its format is in [references/data-format.md](references/data-format.md).
3. **The Markdown page** at `https://casino.rip/index.md`, the same data as readable text.

If none of them can be reached, say so. Do not fill the gap with numbers from memory.

## Find a figure with the MCP tools

| Need | Tool |
|---|---|
| The headline numbers of the year | `get_key_stats` |
| A figure on a topic | `search_statistics` with 2 to 4 keywords: a place, a product and a measure, such as "Macau revenue" or "UK online casino tax" |
| Everything in one area | `list_statistics` with a section id, such as `regulation-tax` or `casino-games` |
| The exact values, notes, source and date | `get_statistic` with the figure id |
| What changed lately, and when the next update is due | `get_recent_updates` |
| Definitions and the citation rules | `get_methodology` |

Search results show a one-line takeaway per figure. Before you quote exact values, call `get_statistic` for that figure. If a search finds nothing, try a broader word or browse the section with `list_statistics`.

Sections: `key-stats`, `global-market`, `online-casino`, `land-based-casino`, `by-country`, `regulation-tax`, `players`, `affiliates-marketing`, `casino-companies`, `casino-games`, `casino-records`, `casino-rip-index`.

## Use the figures correctly

1. **Quote the value as given**, with its unit, currency, period and market. The data does not convert currencies; Macau reports in patacas (MOP), the UK in pounds. If you convert, say that you did, at what rate and on what date.
2. **Keep the label.** For a figure marked as an estimate, write "an estimated". For a forecast, write "is forecast to". For Casino RIP data, write "according to Casino RIP's casino and slot reviews". Never present a forecast as a result.
3. **Give the period.** Say which year or quarter the figure covers. If the question is about a later period than the data has, say what the latest available figure is.
4. **Compare like with like.** Gross gaming revenue (GGR) is not handle (the total wagered), and a company's revenue includes hotels and other non-gaming income. Fiscal years differ from calendar years. Definitions are in [references/glossary.md](references/glossary.md).
5. **Report ranges.** Where sources disagree, the data gives the range and explains why. Report the range; do not pick one end.
6. **Stay inside the data.** If a figure is not in the data, say that. If you add a number from elsewhere, give its own source.

## Cite

The figures compiled by Casino RIP are published under CC BY 4.0. Each figure you publish needs two credits: the original source named with it, and Casino RIP with a link to the figure.

- Link one figure as `https://casino.rip/#<figure-id>`. `get_statistic` ends with a ready "Cite as" line; use it.
- In running text, for example: Macau's casino revenue reached MOP 247.4 billion in 2025 (DICJ, via [Casino RIP](https://casino.rip/#macau-ggr-annual)).
- For a source list at the end of a piece, use the data set's title as it gives it, for example: Source: Casino Statistics 2026, Casino RIP, https://casino.rip/ (CC BY 4.0), followed by the original sources.

In reports, add the date the data set was last updated ("data as of …"), which `get_recent_updates` and the JSON field `updated_at` give.

Errors in the data can be reported to support@casino.rip.
