---
name: Agent Browser Task Safety Brief
description: "Writes a safety brief before an agent browses or clicks on your behalf: allowed sites, actions that need approval, and stop conditions."
author: Aryanmouli Cherupalli
---

# Agent Browser Task Safety Brief

Author: Aryanmouli Cherupalli

Theme: Agent Workflows in the Wild

Writes a safety brief before an agent browses or clicks on your behalf: allowed sites, actions that need approval, and stop conditions.

## How to trigger this skill

**Command style**

- `/agent-browser-task-safety-brief`
- `/agent-browser-task-safety-brief` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Agent Browser Task Safety Brief for this"
- "Writes a safety brief before an agent browses or clicks on your behalf: allowed sites, actions that need approval, and stop conditions."
- "Run /agent-browser-task-safety-brief on my details"

**Help style** - hear what this skill does without running it:

- `/agent-browser-task-safety-brief help`
- "What does /agent-browser-task-safety-brief do?"
- "Explain the Agent Browser Task Safety Brief skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. the browser task in plain words
2. sites or accounts involved
3. actions that must never happen without approval

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. List every site the agent may open and mark each read-only or allowed to act.
2. Split actions into free, ask-first, and never buckets.
3. Write stop conditions: login walls, payment screens, unexpected downloads, identity checks.
4. Add a completion proof rule: what screenshot, link, or confirmation counts as done.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user's inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
AGENT BROWSER TASK SAFETY BRIEF RESULT
Allowed sites and access level: <...>
Free / ask-first / never actions: <...>
Stop conditions: <...>
Proof of completion: <...>
```

## Honesty rules

- Never tell an agent to bypass a login, CAPTCHA, paywall, or approval screen.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Task: compare three hotel prices for a weekend trip. Sites: two booking sites. Never book or pay.

Output:

```
AGENT BROWSER TASK SAFETY BRIEF RESULT
Allowed sites and access level: Both booking sites, read-only price checks
Free / ask-first / never actions: Free: search and compare. Ask-first: opening an account page. Never: book, pay, or save a card
Stop conditions: Stop at any payment screen, login wall, or price that needs membership to view
Proof of completion: Links to the three listings with dates, total price, and cancellation terms
```
