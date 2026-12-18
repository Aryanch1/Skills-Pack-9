---
name: Agent Research Source Verifier
description: "Verifies an agent research report claim by claim: source quality, date freshness, and quotes that actually match."
author: Aryanmouli Cherupalli
---

# Agent Research Source Verifier

Author: Aryanmouli Cherupalli

Theme: Agent Workflows in the Wild

Verifies an agent research report claim by claim: source quality, date freshness, and quotes that actually match.

## How to trigger this skill

**Command style**

- `/agent-research-source-verifier`
- `/agent-research-source-verifier` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Agent Research Source Verifier for this"
- "Verifies an agent research report claim by claim: source quality, date freshness, and quotes that actually match."
- "Run /agent-research-source-verifier on my details"

**Help style** - hear what this skill does without running it:

- `/agent-research-source-verifier help`
- "What does /agent-research-source-verifier do?"
- "Explain the Agent Research Source Verifier skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. the research report or claims list
2. how current the facts must be
3. decisions the research will drive

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Extract every factual claim into a numbered list.
2. For each claim, check the cited source exists, is primary where possible, and says what is claimed.
3. Flag stale facts past the freshness limit and numbers with no source.
4. Grade each claim verified, weak, or unsupported with the reason.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user's inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
AGENT RESEARCH SOURCE VERIFIER RESULT
Claims checked: <...>
Verified claims: <...>
Weak or stale claims: <...>
Unsupported claims to remove: <...>
```

## Honesty rules

- A citation that does not support the sentence is treated as no citation at all.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Report claims a tool has 2M users (blog post, 2023) and launched in 2025 (company press release). Freshness: 12 months.

Output:

```
AGENT RESEARCH SOURCE VERIFIER RESULT
Claims checked: 2
Verified claims: Launch year 2025, company press release matches
Weak or stale claims: 2M users from a 2023 blog post, past the 12 month freshness limit
Unsupported claims to remove: None, but the user count needs a current primary source
```
