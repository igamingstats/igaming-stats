# The JSON data set

`https://casino.rip/data/casino-statistics.json` holds every figure on the Casino Statistics page. Use it when the MCP server is not connected.

## Top level

| Field | Meaning |
|---|---|
| `name` | Title of the data set, such as "Casino Statistics 2026". Use it in citations. |
| `publisher` | "Casino RIP" |
| `url` | `https://casino.rip/` |
| `license` | CC BY 4.0 |
| `updated_at` | Date of the last weekly update, `YYYY-MM-DD` |
| `key_stats` | The headline figures, in the same shape as tile items (below) |
| `sections` | The sections, in page order |

## Sections

Each section has `id`, `heading`, `lead` (intro paragraphs, which may contain `<strong>` tags) and `blocks`, the figures.

Section ids: `global-market`, `online-casino`, `land-based-casino`, `by-country`, `regulation-tax`, `players`, `affiliates-marketing`, `casino-companies`, `casino-games`, `casino-records`, `casino-rip-index`.

## Figures (blocks)

Every block has a `type` and an `id`. Link a figure as `https://casino.rip/#<id>`.

Most blocks also have `title`, `subtitle` (unit and scope), `takeaway` (the main point in one sentence), `note` (caveats and how a number was derived) and `source`.

| `type` | Where the values are |
|---|---|
| `columns`, `line` | `categories` (usually years) and `series[]`, each with `label` and `values` in the same order as `categories`. `forecastFrom`, when present, is the first category that is a forecast. |
| `bars` | `rows[]` with `label`, `value` and an optional `note`. `valueLabel` names the measure. |
| `split` | `parts[]` with `label` and `value`: the shares of one total. |
| `table` | `columns[]` (`key`, `label`) and `rows[]` keyed by those columns. Rows may have their own `period`, `change`, `note` and `source`. |
| `tiles` | `items[]` with `label`, `value` (already formatted, such as "$293B"), `context` (market and period), an optional `delta` and its own `source`. |
| `facts` | `items[]` with `text` and its own `source`. |
| `timeline` | `items[]` with `date`, `title`, `text`, `status` and `source`. |

`format` tells how to print a number: `prefix`, `suffix` and `decimals`, such as `$` + `B` for US dollar billions.

## Sources and labels

- `source` has `name`, `url` and `date`, the date the source published the figure. A source on an item or row overrides the block's source.
- `kind` marks figures that are not plain reported results: `estimate` (a third-party model, mostly H2 Gambling Capital), `forecast` (a projection) and `first-party` (counted by Casino RIP from its own casino and slot reviews, the `casino-rip-index` section). No `kind` means a reported figure.

Keep these labels when you write about a figure. See the rules in SKILL.md.
