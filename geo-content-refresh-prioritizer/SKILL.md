---
name: GEO Content Refresh Prioritizer
description: "Prioritizes which pages to refresh for AI search visibility: citation potential, staleness, and revenue closeness."
author: Aryanmouli Cherupalli
---

# GEO Content Refresh Prioritizer

Author: Aryanmouli Cherupalli

Theme: AI Search and GEO Visibility

Prioritizes which pages to refresh for AI search visibility: citation potential, staleness, and revenue closeness.

## How to trigger this skill

**Command style**

- `/geo-content-refresh-prioritizer`
- `/geo-content-refresh-prioritizer` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use GEO Content Refresh Prioritizer for this"
- "Prioritizes which pages to refresh for AI search visibility: citation potential, staleness, and revenue closeness."
- "Run /geo-content-refresh-prioritizer on my details"

**Help style** - hear what this skill does without running it:

- `/geo-content-refresh-prioritizer help`
- "What does /geo-content-refresh-prioritizer do?"
- "Explain the GEO Content Refresh Prioritizer skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. page list with topics
2. last updated dates
3. pages closest to revenue

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Score pages on how often AI answers cite this topic type.
2. Penalize staleness: old stats, dead products, changed prices.
3. Boost pages near money: pricing, comparisons, how-to-buy.
4. Output a refresh order with the specific fix per page.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user's inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
GEO CONTENT REFRESH PRIORITIZER RESULT
Scoring method: <...>
Refresh order: <...>
Fix per page: <...>
Skip list: <...>
```

## Honesty rules

- Refresh means genuinely updating facts, not changing dates to look fresh.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Pages: pricing (updated 2024), comparison guide (2025), company history (2023), setup tutorial (2026).

Output:

```
GEO CONTENT REFRESH PRIORITIZER RESULT
Scoring method: Citation potential plus staleness plus revenue closeness, each 1 to 5
Refresh order: Pricing first, comparison guide second, setup tutorial light touch
Fix per page: Pricing needs current plans; comparison needs new rival features
Skip list: Company history, low citation value, refresh yearly only
```
