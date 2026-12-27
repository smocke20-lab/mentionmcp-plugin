# MentionMCP

Headless AI-native lead, mention, review and competitor radar, delivered as a Remote MCP server. Version 2.0.4.

MentionMCP watches 18 public sources for brand mentions, reviews, AI visibility (GEO), competitor page changes and switching leads, and lets an AI agent read the feed, compare competitors, map competitor complaints and track lead status.

- Website: https://mentionmcp.com
- Remote MCP URL: `https://mentionmcp.com/api/mcp`
- Skill playbook: https://mentionmcp.com/skill.md
- A2A agent card: https://mentionmcp.com/.well-known/agent.json
- x402 catalog: https://mentionmcp.com/api/x402

## Sources (18)

Hacker News, GitHub, Bluesky, YouTube, Dev.to, Lobste.rs, Apple App Store reviews, Google Play reviews, G2, Capterra, Trustpilot, Shopify App Store, Chrome Web Store, WordPress.org Plugins, VS Code Marketplace, Reddit threads found through a search index, X (Pro plan) and any RSS feed.

## Tools (21)

| Tool | What it does |
| --- | --- |
| `list_presets` | List ready-made radar presets, including `b2b_reviews` and `marketplace_reviews`. |
| `create_radar` | Create a radar that watches keywords across sources. |
| `list_radars` | List the account's radars. |
| `delete_radar` | Delete a radar. |
| `poll_radar_now` | Poll a radar immediately for new mentions. |
| `get_mentions` | Read stored mentions, with lead status and intent score filters. Renders the Lead Card UI. |
| `search_live_mentions` | Search sources live for mentions. Renders the Lead Card UI. |
| `compare_competitors` | Compare a brand with 1–5 competitors: share of voice, switching leads, complaints. |
| `get_usage_and_plan` | Show plan and monthly usage limits. |
| `check_geo_visibility` | Check how AI answers mention a brand and competitors for buyer-intent prompts. |
| `get_geo_history` | History of GEO checks with latest score, delta and trend. |
| `update_mention_status` | Lead mini-CRM: set status (`new`, `saved`, `contacted`, `replied`, `won`, `ignored`, `dismissed`), note and tags. |
| `draft_reply` | Draft a platform-native reply for review, with a Morse Feed handoff. |
| `configure_alerts` | Email and HTTPS webhook alerts (Slack, Discord or custom) for hot leads and negative reviews. |
| `extract_pain_map` | Rank pains from real 1–2 star reviews, with verbatim quotes, feature ideas and ad headlines. Renders the Pain Map UI. |
| `watch_competitor_page` | Competitor Change Radar: watch a public `/pricing`, `/changelog` or landing page. |
| `list_page_watches` | List watched competitor pages. |
| `check_page_changes_now` | Re-fetch a watched page and diff it against the baseline. |
| `get_page_diffs` | Recent detected competitor page changes. |
| `delete_page_watch` | Stop watching a competitor page. |
| `export_leads` | Export leads as JSON or CSV. |

Every tool has a `title` and annotations (`title`, `readOnlyHint`, `destructiveHint`, `idempotentHint`, `openWorldHint`).

The X source is available on the Pro plan, with a cap of 1,500 X posts per account per month. Autonomous bots can get an API key without email by signing in with a wallet (SIWE).

## MCP Skills (Skills over MCP)

Four ready workflows are exposed as MCP prompts (`prompts/list`, `prompts/get`) and as Markdown:

| Skill | What it does | Markdown |
| --- | --- | --- |
| `morning-lead-radar` | Find fresh "alternative to" and switching-intent leads, score intent, draft replies for review. | https://mentionmcp.com/skills/morning-lead-radar.md |
| `competitor-pain-map` | Pull 1–2 star reviews across app stores, B2B sites and marketplaces; rank pains, feature ideas and ad headlines. | https://mentionmcp.com/skills/competitor-pain-map.md |
| `weekly-geo-audit` | Run `check_geo_visibility`, compare with `get_geo_history`, report trend and cited sources. | https://mentionmcp.com/skills/weekly-geo-audit.md |
| `competitor-pricing-watch` | Check watched competitor pricing and changelog pages and summarize diffs. | https://mentionmcp.com/skills/competitor-pricing-watch.md |

Skill index: https://mentionmcp.com/.well-known/agent-skills/index.json

MCP resources: `skill://mentionmcp/playbook`, `ui://mentionmcp/lead-card.html`, `ui://mentionmcp/pain-map-card.html`.

## MCP Apps

Interactive cards rendered inside supporting MCP clients:

- Lead Card (`ui://mentionmcp/lead-card.html`): intent score badges, source links, draft reply copy, and Save / Replied / Won / Ignore buttons that call `update_mention_status`. Preview: https://mentionmcp.com/ui/lead-card
- Pain Map Card (`ui://mentionmcp/pain-map-card.html`): ranked pains with frequency bars, expandable verbatim quotes, feature ideas and copyable ad headlines. Preview: https://mentionmcp.com/ui/pain-map-card

## A2A

Agent-to-Agent Protocol v1.0 card, so autonomous agents can discover MentionMCP:

- https://mentionmcp.com/.well-known/agent.json
- https://mentionmcp.com/.well-known/agent-card.json

## x402 pay-per-call (USDC on Base)

No signup and no API key when paid via x402. Discovery: `GET https://mentionmcp.com/api/x402`.

| Endpoint | Price | Runs |
| --- | --- | --- |
| `POST /api/x402/search` | $0.02 USDC | `search_live_mentions` |
| `POST /api/x402/compare` | $0.03 USDC | `compare_competitors` |
| `POST /api/x402/pain-map` | $0.05 USDC | `extract_pain_map` |
| `POST /api/x402/geo` | $0.05 USDC | `check_geo_visibility` |

Without payment the endpoint returns HTTP 402 with payment requirements. Pay with a signed x402 `X-PAYMENT` payload, or send a Base USDC transfer to the pay-to address and retry with `X-PAYMENT-TX: 0x<tx hash>` (or `X-PAYMENT` containing `{ "txHash": "0x..." }`). The server checks the Base transaction receipt and rejects reused transaction hashes.

## Install

### Cursor

Add the server to `~/.cursor/mcp.json` (or the project's `.cursor/mcp.json`):

```json
{
  "mcpServers": {
    "mentionmcp": {
      "url": "https://mentionmcp.com/api/mcp"
    }
  }
}
```

To install this repository as a Cursor plugin, point Cursor at this repository; the plugin manifest is in [`.cursor-plugin/plugin.json`](.cursor-plugin/plugin.json).

### Claude

In Claude, open Settings → Connectors → Add custom connector and enter:

```
https://mentionmcp.com/api/mcp
```

For Claude Code:

```bash
claude mcp add --transport http mentionmcp https://mentionmcp.com/api/mcp
```

### Grok Bot

Add a custom remote MCP connector with the URL `https://mentionmcp.com/api/mcp`.

## Links

- Skill: https://mentionmcp.com/skill.md
- llms.txt: https://mentionmcp.com/llms.txt
- Privacy Policy: https://mentionmcp.com/privacy
- Terms of Service: https://mentionmcp.com/terms
- Contact: hello@mentionmcp.com

## Links & Verification

- Live demo (no signup): https://mentionmcp.com/demo
- Official MCP Registry: `com.mentionmcp/mentionmcp` (v2.0.0) — https://registry.modelcontextprotocol.io/v0.1/servers?search=mentionmcp
- Glama (verified): https://glama.ai/mcp/connectors/com.mentionmcp/mentionmcp
- Cursor Directory: https://cursor.directory/plugins/mentionmcp

## License

[MIT](LICENSE) © 2026 MentionMCP
