---
name: pre-launch-sentiment-check
description: Use when the user is preparing a launch and asks what people say about the product name or category: check name and category sentiment, pains reported by competitors' customers, and whether AI answers mention the brand.
---

# Pre-launch sentiment check

Use this before a Product Hunt, directory or public launch.

## Steps
1. Call `search_live_mentions` for the product name with `detail: "compact"`, `max_results: 25` and a 7-30 day window. Note existing mentions, name collisions (`relevance: "offtopic"`) and sentiment.
2. Call `search_live_mentions` for the category or main competitors with the same compact settings.
3. Call `extract_pain_map` for 1-3 competitors and collect top pains and exact buyer phrases.
4. Call `check_geo_visibility` with the brand and 1-3 buyer-intent prompts.
5. Report sentiment and name risks, top category pains, which pains to lead with, AI visibility status, and 3 launch-message suggestions in buyers' own words.

## Rules
- Quote only real returned mentions and reviews. If a step needs a key or plan the user lacks, say so and continue.
