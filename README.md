# MentionMCP

[![MentionMCP MCP connector](https://glama.ai/mcp/connectors/com.mentionmcp/mentionmcp/badges/score.svg)](https://glama.ai/mcp/connectors/com.mentionmcp/mentionmcp)
[![Official MCP Registry](https://img.shields.io/badge/MCP_Registry-com.mentionmcp%2Fmentionmcp-blue)](https://registry.modelcontextprotocol.io/v0.1/servers?search=mentionmcp)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

[![Add to Cursor](https://cursor.com/deeplink/mcp-install-dark.svg)](https://cursor.com/install-mcp?name=mentionmcp&config=eyJ1cmwiOiJodHRwczovL21lbnRpb25tY3AuY29tL2FwaS9tY3AifQ==)
[![Add to VS Code](https://img.shields.io/badge/VS_Code-Add_to_VS_Code-0098FF?style=flat-square&logo=visualstudiocode&logoColor=white)](https://insiders.vscode.dev/redirect/mcp/install?name=mentionmcp&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fmentionmcp.com%2Fapi%2Fmcp%22%7D)

**Live demo (no signup):** https://mentionmcp.com/demo

Headless AI-native lead, mention, review and competitor radar, delivered as a Remote MCP server. Version 2.0.17.

MentionMCP watches 19 public sources for brand mentions, reviews, AI visibility (GEO), competitor page changes and switching leads, and lets an AI agent read the feed, compare competitors, map competitor complaints and track lead status.

- Website: https://mentionmcp.com
- Remote MCP URL: `https://mentionmcp.com/api/mcp`
- Skill playbook: https://mentionmcp.com/skill.md
- A2A agent card: https://mentionmcp.com/.well-known/agent.json
- x402 catalog: https://mentionmcp.com/api/x402

## Sources (19)

Hacker News, GitHub, Bluesky, YouTube, Dev.to, Lobste.rs, Apple App Store reviews, Google Play reviews, G2, Capterra, Trustpilot, Shopify App Store, Chrome Web Store, WordPress.org Plugins, VS Code Marketplace, Reddit threads found through a search index, Discourse community forums, X (Pro plan) and any RSS feed.

## Tools (12 core tools by default, 21 in full mode)

By default `tools/list` returns 12 core tools, where `manage_radars` groups the radar tools and `manage_page_watches` groups the page-watch tools, and `check_geo_visibility` includes GEO history. The table lists all 21 tools available in full mode (`?toolset=full` or `toolset: "full"`).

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
| `draft_reply` | Draft a platform-native reply for a human to review before posting. |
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

## Data Modification, Deletion & Safety

This section describes, in plain English, every MentionMCP tool that creates, changes or deletes data, and every tool that can send something.

**What MentionMCP never does on its own**

- MentionMCP never posts replies, comments or posts, and never publishes anything to social media, forums, review sites or any other external service. There is no tool that posts or publishes.
- `draft_reply` is **draft-only**: it returns a suggested reply for a human to read, edit and post manually if they choose. It never sends or posts the draft anywhere.
- MentionMCP never deletes, edits or hides content on external websites or accounts. The delete tools below only remove records inside the user's own MentionMCP workspace.
- No MCP tool charges a card, moves money or changes account access, API keys or permissions. The optional x402 pay-per-call HTTP endpoints are separate from the MCP tools: a payment happens only when the caller deliberately signs and sends an x402 payment.

**Tools that delete data (only inside the user's own MentionMCP workspace)**

| Tool | What it deletes |
| --- | --- |
| `delete_radar` | Permanently deletes one saved radar from the user's MentionMCP workspace, together with any alert rule attached to that radar. It does not touch anything outside MentionMCP. |
| `delete_page_watch` | Stops watching a competitor page and permanently deletes that page watch and its stored diffs from the user's MentionMCP workspace. The competitor's website is not affected. |

**Tools that send notifications (only to the account owner)**

| Tool | What it sends |
| --- | --- |
| `configure_alerts` | Saves the user's alert settings (email on/off, an HTTPS webhook URL such as Slack or Discord, thresholds, cooldown). If `send_test: true` is passed, it sends one test alert to the email address on the user's own MentionMCP account and/or to the webhook URL the user configured. Later, when a radar finds new hot leads or negative reviews, or a watched competitor page changes, MentionMCP sends those alerts to the same places: the account owner's own email and/or the webhook the owner set up. Alerts are never sent to authors of mentions or to any third party. Email and webhook delivery is available on paid plans only; on the Free plan this tool can only show the current settings. |

**Tools that create or change data inside the user's MentionMCP workspace**

| Tool | What it creates or changes |
| --- | --- |
| `create_radar` | Creates a new saved radar (keywords, sources) in the user's workspace, within the plan limit. |
| `poll_radar_now` | Checks a saved radar immediately and stores the newly found mentions in the user's workspace. If alerts are enabled, new matching mentions can trigger an alert to the account owner. |
| `update_mention_status` | Changes the lead status (`new`, `saved`, `contacted`, `replied`, `won`, `ignored`, `dismissed`), note and tags of a stored mention in the user's workspace. The status is only a label in MentionMCP; it does not contact anyone or post anything. The Lead Card buttons (Save / Replied / Won / Ignore) call this tool. |
| `watch_competitor_page` | Saves a new competitor page watch and its baseline snapshot in the user's workspace. |
| `check_page_changes_now` | Re-fetches a watched competitor page and stores the detected diff in the user's workspace. If alerts are enabled, a detected change can trigger an alert to the account owner. |
| `check_geo_visibility` | Runs an AI-visibility check and saves the result in the user's GEO history and usage counters. |
| `extract_pain_map` | Builds a pain map from public reviews and counts the call against the user's daily and monthly quota. |
| `draft_reply` | Returns a draft reply for human review and counts it against the user's monthly draft quota. Nothing is posted. |

All other tools (`list_presets`, `list_radars`, `get_mentions`, `search_live_mentions`, `compare_competitors`, `get_usage_and_plan`, `get_geo_history`, `list_page_watches`, `get_page_diffs`, `export_leads`) only read data.

The workflow skills in this repository follow the same rule: replies and posts are drafted for human review, and nothing is published, scheduled or sent without the user's explicit approval.

## What's new since v2.0.9

- Version 2.0.17. Public listings describe 19 live sources, including Discourse community forums.
- `search_live_mentions` has a keyless trial: 3 searches per day without an API key. A free API key is available at https://mentionmcp.com/auth.
- The live demo at https://mentionmcp.com/demo needs no signup. It has dynamic Open Graph cards and share buttons for results.

## What's new in v2.0.7–v2.0.9

- `search_live_mentions` adds `detail: "compact"` (about 60% smaller responses, with `max_snippet_chars`), an overall `max_results` cap (with an API key, quota is charged only for mentions actually returned), `relevance_score` / `relevance` (`likely`, `unclear`, `offtopic`) brand reranking, soft boosts `domain` and `context_terms`, whole-word / phrase `exclude_keywords`, and `preset` (including `preset: "fast_pulse"`: Hacker News, Bluesky, Lobste.rs).
- v2.0.8: cache headers and faster repeated searches, smaller icons, security headers.
- v2.0.9: the server advertises the Skills extension `io.modelcontextprotocol/skills` and answers `skills/list` and `skills/get`. Each skill's `SKILL.md` is readable at `skill://mentionmcp/<skill>/SKILL.md`. The Lead Card shows the `relevance` badge and hides status buttons on live-only results that have no `mention_id`.

## Workflow skills (this repository)

The `skills/` directory ships ready workflows for plugin hosts (Cursor, Claude, ChatGPT, Gemini CLI):

| Skill | What it does |
| --- | --- |
| [`daily-lead-radar`](skills/daily-lead-radar/SKILL.md) | Daily compact search for switching-intent posts, keeps `relevance: likely` leads, drafts replies for the top 3 for review. |
| [`competitor-weakness-audit`](skills/competitor-weakness-audit/SKILL.md) | Top 3 competitor weaknesses from pain maps, switching leads and pricing diffs, plus 3 positioning ideas. |
| [`pre-launch-sentiment-check`](skills/pre-launch-sentiment-check/SKILL.md) | Pre-launch check of name sentiment, category pains and AI-answer visibility. |
| [`buyer-pain-content-loop`](skills/buyer-pain-content-loop/SKILL.md) | Find buyer pains, draft from their phrases, publish only after explicit human approval, then measure. |

## MCP Skills (Skills over MCP)

The server declares the `io.modelcontextprotocol/skills` extension (`skills/list`, `skills/get`). Eight workflows are also exposed as MCP prompts (`prompts/list`, `prompts/get`) and as Markdown. The original four:

| Skill | What it does | Markdown |
| --- | --- | --- |
| `morning-lead-radar` | Find fresh "alternative to" and switching-intent leads, score intent, draft replies for review. | https://mentionmcp.com/skills/morning-lead-radar.md |
| `competitor-pain-map` | Pull 1–2 star reviews across app stores, B2B sites and marketplaces; rank pains, feature ideas and ad headlines. | https://mentionmcp.com/skills/competitor-pain-map.md |
| `weekly-geo-audit` | Run `check_geo_visibility`, compare with `get_geo_history`, report trend and cited sources. | https://mentionmcp.com/skills/weekly-geo-audit.md |
| `competitor-pricing-watch` | Check watched competitor pricing and changelog pages and summarize diffs. | https://mentionmcp.com/skills/competitor-pricing-watch.md |

The v2.0.9 recipes `daily-lead-radar`, `competitor-weakness-audit`, `pre-launch-sentiment-check` and `efficient-brand-search` are served the same way (`https://mentionmcp.com/skills/<skill>.md`).

Skill index: https://mentionmcp.com/.well-known/agent-skills/index.json

MCP resources: `skill://mentionmcp/playbook`, `ui://mentionmcp/lead-card.html`, `ui://mentionmcp/pain-map-card.html`.

## MCP Apps

Interactive cards rendered inside supporting MCP clients:

- Lead Card (`ui://mentionmcp/lead-card.html`): intent score badges, a `relevance` badge (`likely` / `unclear` / `offtopic`), source links, draft reply copy, and Save / Replied / Won / Ignore buttons that call `update_mention_status` (hidden for live-only results without a `mention_id`). Preview: https://mentionmcp.com/ui/lead-card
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

[![Add to Cursor](https://cursor.com/deeplink/mcp-install-dark.svg)](https://cursor.com/install-mcp?name=mentionmcp&config=eyJ1cmwiOiJodHRwczovL21lbnRpb25tY3AuY29tL2FwaS9tY3AifQ==)

Direct link: `cursor://anysphere.cursor-deeplink/mcp/install?name=mentionmcp&config=eyJ1cmwiOiJodHRwczovL21lbnRpb25tY3AuY29tL2FwaS9tY3AifQ==`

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

### VS Code

[![Add to VS Code](https://img.shields.io/badge/VS_Code-Add_to_VS_Code-0098FF?style=flat-square&logo=visualstudiocode&logoColor=white)](https://insiders.vscode.dev/redirect/mcp/install?name=mentionmcp&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fmentionmcp.com%2Fapi%2Fmcp%22%7D)

Add the server to `.vscode/mcp.json` (or the user `mcp.json`):

```json
{
  "servers": {
    "mentionmcp": {
      "type": "http",
      "url": "https://mentionmcp.com/api/mcp"
    }
  }
}
```

### Windsurf

Add the server to `~/.codeium/windsurf/mcp_config.json`:

```json
{
  "mcpServers": {
    "mentionmcp": {
      "serverUrl": "https://mentionmcp.com/api/mcp"
    }
  }
}
```

### Gemini CLI

```bash
gemini extensions install https://github.com/smocke20-lab/mentionmcp-plugin
```

The extension manifest is [`gemini-extension.json`](gemini-extension.json) and points at the remote server `https://mentionmcp.com/api/mcp`.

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
- Official MCP Registry: `com.mentionmcp/mentionmcp` — https://registry.modelcontextprotocol.io/v0.1/servers?search=mentionmcp
- Glama (verified): https://glama.ai/mcp/connectors/com.mentionmcp/mentionmcp
- Cursor Directory: https://cursor.directory/plugins/mentionmcp

## License

[MIT](LICENSE) © 2026 MentionMCP
