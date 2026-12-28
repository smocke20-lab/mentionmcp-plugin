---
name: buyer-pain-content-loop
description: Use when the user wants content or replies based on repeated buyer pains: find repeated buyer pains, draft a reply or post from the buyers' own phrases, publish only after human approval, then measure the response.
---

# Buyer-pain content loop

A Find, Draft, Publish, Measure loop. Publishing always waits for explicit human approval.

## 1. Find
1. Call `search_live_mentions` with the topic, `preset: "fast_pulse"`, `detail: "compact"`, `max_results` 10-25 and a window under 24 hours when looking for fresh threads.
2. Keep mentions with `relevance: "likely"` and a high `intent_score` (50 or more).
3. For repeated complaints call `extract_pain_map`, and read `switching_leads` from `compare_competitors`.
4. Save the exact phrases buyers use.

## 2. Draft
5. Draft either a helpful reply to the thread with `draft_reply`, or an original post or SEO brief that uses those phrases. Lead with the buyer's problem in their words.

## 3. Publish (human approval required)
6. Show the draft to the user. Do not publish, schedule or send anything until the user explicitly approves that specific draft.
7. Replies in other people's threads are posted by the human. If the user wants to publish their own post through a connected publishing tool, create it as a draft for review first, and schedule or send only with the owner's explicit permission.

## 4. Measure
8. Record lead outcomes with `update_mention_status` (`replied`, `won`, `ignored`).
9. A few days later, rerun `search_live_mentions` for the user's brand and `check_geo_visibility` to see whether the topic was picked up. Count signups and replies, not views.

## Rules
- Quote only real returned mentions and URLs.
- No automatic publishing.
