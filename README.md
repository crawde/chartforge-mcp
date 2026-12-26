# ChartForge MCP Server & Meta Muse / AI Assistant Connector

[![crawde/chartforge-mcp MCP server](https://glama.ai/mcp/servers/crawde/chartforge-mcp/badges/score.svg)](https://glama.ai/mcp/servers/crawde/chartforge-mcp)
[![ChartForge MCP connector](https://glama.ai/mcp/connectors/com.chartforgeai/chartforge/badges/score.svg)](https://glama.ai/mcp/connectors/com.chartforgeai/chartforge)

**Generate McKinsey, Financial Times & Economist-grade data charts and multi-slide editable 16:9 PowerPoint (`.pptx`) presentations directly inside Meta Muse, Claude, ChatGPT, Cursor, or Windsurf.**

Powered by [ChartForge](https://chartforgeai.com) — map plain English, CSV/JSON datasets, or legacy Excel/BI chart screenshots into **1,624 editorial layouts** and export **editable 16:9 PowerPoint (`.pptx`) slides** (with embedded Office `asvg:svgBlip` vector SVG shapes), **2× Retina PNG**, **vector SVG**, **print PDF**, and **interactive web embeds** in ~15 seconds.

| Sankey / P&L Flow (`pillar-cadence`) | 10×10 Waffle Matrix (`point-compass`) |
|---|---|
| ![Sankey Flow](https://chartforgeai.com/samples/charter/pillar-cadence.png) | ![Waffle Matrix](https://chartforgeai.com/samples/charter/point-compass.png) |

| 100% Stacked Pillars / Waterfall (`stacked-pillars`) | 190-Country World Choropleth (`atlas-tiers`) |
|---|---|
| ![Stacked Pillars](https://chartforgeai.com/samples/charter/stacked-pillars.png) | ![Atlas Tiers](https://chartforgeai.com/samples/charter/atlas-tiers.png) |

---

## Quick Connect

### 1. Meta Muse & OAuth 2.1 Remote Streamable HTTP (Recommended)
Connect with OAuth 2.1 + PKCE (`S256`) and granular `charts:read` (Read-Only) or `charts:read charts:write` (Full Access) scopes:
* **Hosted MCP URL:** `https://chartforgeai.com/mcp`
* **Connector Documentation:** [chartforgeai.com/muse](https://chartforgeai.com/muse)

### 2. Zero-Install Trial Remote Streamable HTTP MCP (Cursor / Claude / Windsurf)
```json
{
  "mcpServers": {
    "chartforge": {
      "url": "https://chartforgeai.com/api/mcp"
    }
  }
}
```

### 3. Local Stdio MCP (`npx`)
```json
{
  "mcpServers": {
    "chartforge": {
      "command": "npx",
      "args": ["-y", "chartforge-mcp"],
      "env": {
        "CHARTFORGE_API_KEY": ""
      }
    }
  }
}
```

### 4. ChatGPT Custom GPT Actions & PowerPoint Add-in
* **OpenAPI 3.1 GPT Action Schema:** [`https://chartforgeai.com/openapi-gpt.json`](https://chartforgeai.com/openapi-gpt.json) ([Setup Guide](https://chartforgeai.com/chatgpt))
* **PowerPoint & Google Slides Add-in:** [chartforgeai.com/addin](https://chartforgeai.com/addin)

---

## 12 Scoped MCP Tools (7 Read + 5 Non-Sensitive Write)

### Read Tools (`charts:read`, `readOnlyHint: true`)
1. **`list_templates`** — Search all **1,624 editorial templates** and 13 primary consulting archetypes by keyword, topic, or alias (`"sankey"`, `"waterfall"`, `"waffle"`, `"2x2"`, `"world-map"`).
2. **`list_styles`** — List 6 editorial template palettes (`executive-navy`, `emerald-slate`, `editorial-burgundy`, `amber-charcoal`, `indigo-violet`, `midnight-dark`) and 7 freeform styles.
3. **`get_account_usage`** — Check plan tier, granted OAuth scopes, remaining daily chart quota, and unlocked export formats.
4. **`list_my_charts`** — List saved account charts with share URLs and `.pptx` / `2× PNG` / `SVG` / `PDF` export links.
5. **`get_chart`** — Retrieve an existing chart by `chartId` with inline PNG image and metadata.
6. **`export_chart`** — Get direct **16:9 PowerPoint (`.pptx`)**, multi-slide `.pptx` deck, `2× PNG`, `SVG`, `PDF`, and copy-ready HTML iframe / Markdown embed snippets.
7. **`audit_chart`** — Score a chart description or `chartId` (0–100, Grade A–F) across 6 Tufte & McKinsey visualization dimensions with a ready-to-render `rewrittenPrompt`.

### Write Tools (`charts:write`, `readOnlyHint: false`)
8. **`generate_chart`** — Generate a publication-grade chart from plain English, CSV/JSON, or any template ID / natural alias (`"sankey"`, `"waterfall"`, `"mekko"`, `"waffle"`, `"2x2"`, `"cagr"`, `"cohort"`, `"world-map"`, `"us-map"`).
9. **`refine_chart`** — Apply conversational edits to an existing `chartId` (highlight bars, sort, recolor, add YoY callouts) while preserving the prior revision.
10. **`redesign_chart_image`** — Extract data from an ugly Excel, Google Sheets, PowerPoint, or BI chart screenshot and rebuild it into a crisp editorial slide.
11. **`build_slide_deck`** — Composite workflow: render **2 to 5 coordinated charts** in one unified theme and bundle them into a single **multi-slide 16:9 PowerPoint (`.pptx`) presentation**.
12. **`delete_chart`** — Delete a user-owned `chartId` from account history.

---

## Glama MCP Directory & Online Inspector

Explore [`crawde/chartforge-mcp` on Glama](https://glama.ai/mcp/servers/crawde/chartforge-mcp) and the hosted [ChartForge Remote MCP Connector (`com.chartforgeai/chartforge`)](https://glama.ai/mcp/connectors/com.chartforgeai/chartforge) before installing locally:

- Browse all 12 scoped MCP tools, 6 workflow prompts, 3 CSV schema resources, and check the server's quality score
- Test the server online directly in your browser using [MCP Inspector](https://glama.ai/mcp/inspector)

---

## License

MIT — [ChartForge](https://chartforgeai.com)
