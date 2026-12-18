---
name: AI Search Prompt Panel Builder
description: "Builds a prompt panel for testing AI search visibility: buyer questions across awareness, comparison, and purchase stages."
author: Aryanmouli Cherupalli
---

# AI Search Prompt Panel Builder

Author: Aryanmouli Cherupalli

Theme: AI Search and GEO Visibility

Builds a prompt panel for testing AI search visibility: buyer questions across awareness, comparison, and purchase stages.

## How to trigger this skill

**Command style**

- `/ai-search-prompt-panel-builder`
- `/ai-search-prompt-panel-builder` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use AI Search Prompt Panel Builder for this"
- "Builds a prompt panel for testing AI search visibility: buyer questions across awareness, comparison, and purchase stages."
- "Run /ai-search-prompt-panel-builder on my details"

**Help style** - hear what this skill does without running it:

- `/ai-search-prompt-panel-builder help`
- "What does /ai-search-prompt-panel-builder do?"
- "Explain the AI Search Prompt Panel Builder skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. product or service and buyer
2. main competitors
3. geographies or segments that matter

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Write awareness prompts buyers ask before knowing brands.
2. Write comparison prompts naming rivals and use cases.
3. Write purchase prompts about price, safety, and alternatives.
4. Balance the panel so no stage dominates and results stay comparable.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user's inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
AI SEARCH PROMPT PANEL BUILDER RESULT
Awareness prompts: <...>
Comparison prompts: <...>
Purchase prompts: <...>
Panel balance note: <...>
```

## Honesty rules

- Prompts mirror real buyer language; leading prompts that flatter you are banned.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Product: invoicing tool for freelancers. Rival: two big accounting suites.

Output:

```
AI SEARCH PROMPT PANEL BUILDER RESULT
Awareness prompts: How do freelancers invoice clients, What should an invoice include
Comparison prompts: Tool versus big suite for solo freelancers, Cheapest invoicing with tax reports
Purchase prompts: Tool pricing, Is tool safe for client data, Tool free trial limits
Panel balance note: Four prompts per stage, twelve total, run monthly
```
