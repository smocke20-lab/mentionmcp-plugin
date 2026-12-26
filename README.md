# MentionMCP

Headless AI-native lead, mention and review radar, delivered as a Remote MCP server.

MentionMCP watches public sources — Reddit, Hacker News, GitHub, Bluesky, Dev.to, YouTube, Product Hunt, Trustpilot, App Store, Google Play and X — for brand mentions, reviews, AI visibility (GEO) and competitor switching leads, and lets an AI agent read the feed, compare competitors and track lead status.

- Website: https://mentionmcp.com
- Remote MCP URL: `https://mentionmcp.com/api/mcp`
- Skill playbook: https://mentionmcp.com/skill.md

## Tools (v1.3)

| Tool | What it does |
| --- | --- |
| `list_presets` | List ready-made radar presets. |
| `create_radar` | Create a radar that watches keywords across sources. |
| `list_radars` | List the account's radars. |
| `delete_radar` | Delete a radar. |
| `poll_radar_now` | Poll a radar immediately for new mentions. |
| `get_mentions` | Read stored mentions, with lead status and intent score filters. |
| `search_live_mentions` | Search sources live for mentions. |
| `compare_competitors` | Compare a brand with competitors: share of voice, switching leads, complaints. |
| `check_geo_visibility` | Check how AI answers mention a brand and competitors for buyer-intent prompts. |
| `update_mention_status` | Set a lead status: `new`, `contacted`, `replied`, `ignored`. |
| `get_usage_and_plan` | Show plan and monthly usage limits. |

Every tool has a `title` and annotations (`readOnlyHint`, `destructiveHint`, `idempotentHint`, `openWorldHint`).

The X source is available on the Pro plan, with a cap of 1,500 X posts per account per month. Autonomous bots can get an API key without email by signing in with a wallet (SIWE).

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
- Privacy Policy: https://mentionmcp.com/privacy
- Terms of Service: https://mentionmcp.com/terms
- Contact: hello@mentionmcp.com

## License

[MIT](LICENSE) © 2026 MentionMCP
