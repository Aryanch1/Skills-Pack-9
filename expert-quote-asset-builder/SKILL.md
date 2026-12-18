---
name: Expert Quote Asset Builder
description: "Builds quotable expert assets AI answers can cite: named experts, crisp claims, credentials, and source pages."
author: Aryanmouli Cherupalli
---

# Expert Quote Asset Builder

Author: Aryanmouli Cherupalli

Theme: AI Search and GEO Visibility

Builds quotable expert assets AI answers can cite: named experts, crisp claims, credentials, and source pages.

## How to trigger this skill

**Command style**

- `/expert-quote-asset-builder`
- `/expert-quote-asset-builder` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Expert Quote Asset Builder for this"
- "Builds quotable expert assets AI answers can cite: named experts, crisp claims, credentials, and source pages."
- "Run /expert-quote-asset-builder on my details"

**Help style** - hear what this skill does without running it:

- `/expert-quote-asset-builder help`
- "What does /expert-quote-asset-builder do?"
- "Explain the Expert Quote Asset Builder skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. expert name and credentials
2. topics they can speak on
3. claims they genuinely hold

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Write three crisp quotes per topic, each one sentence, each defensible.
2. Attach credentials and date so answers can attribute properly.
3. Place quotes on a stable page with clear headings.
4. Plan refresh: re-confirm quotes when facts change.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user's inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
EXPERT QUOTE ASSET BUILDER RESULT
Quotes drafted: <...>
Attribution format: <...>
Placement plan: <...>
Refresh rule: <...>
```

## Honesty rules

- Quotes are the expert's real views, approved by them, never invented for citations.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Expert: a tax accountant, 15 years, topics freelancer taxes. View: quarterly estimates prevent April shock.

Output:

```
EXPERT QUOTE ASSET BUILDER RESULT
Quotes drafted: Freelancers who pay quarterly estimates rarely face April tax shock, says the accountant
Attribution format: Name, CPA, 15 years advising freelancers, dated quote
Placement plan: Expert page plus relevant guide sections with headings
Refresh rule: Re-confirm every tax season or when rates change
```
