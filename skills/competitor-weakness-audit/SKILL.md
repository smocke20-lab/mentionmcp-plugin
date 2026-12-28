---
name: competitor-weakness-audit
description: Use when the user asks where a competitor is weak or how to position against it: audit one competitor, top 3 weaknesses, quotes, pricing changes, positioning ideas.
---

# Competitor weakness audit

Use this when the user asks where a competitor is weak or how to position against it.

## Steps
1. Call `extract_pain_map` for the competitor to rank pains from real 1-2 star reviews.
2. Call `compare_competitors` with the user's brand (or the category) and `competitors: ["<competitor>"]`; read `switching_leads`.
3. Call `get_page_diffs` for watched competitor pages and note recent pricing or plan changes. If the pricing page is not watched, offer `watch_competitor_page` with `page_type: "pricing"`.
4. Pick the top 3 weaknesses. For each: one sentence, 1-2 short supporting quotes or paraphrases with links, and how often it came up.
5. Propose 3 positioning ideas and list exact buyer phrases worth reusing in copy.

## Rules
- Use only returned reviews, mentions and diffs. Never invent quotes, ratings or prices.
- If a tool returns 401 or a plan limit, say which step was skipped and continue.
