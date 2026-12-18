---
name: Break-Even Scenario Planner
description: "Plans break-even scenarios for a product or service: fixed costs, per-unit margin, and units needed under three futures."
author: Aryanmouli Cherupalli
---

# Break-Even Scenario Planner

Author: Aryanmouli Cherupalli

Theme: Small Business Money Moves

Plans break-even scenarios for a product or service: fixed costs, per-unit margin, and units needed under three futures.

## How to trigger this skill

**Command style**

- `/break-even-scenario-planner`
- `/break-even-scenario-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Break-Even Scenario Planner for this"
- "Plans break-even scenarios for a product or service: fixed costs, per-unit margin, and units needed under three futures."
- "Run /break-even-scenario-planner on my details"

**Help style** - hear what this skill does without running it:

- `/break-even-scenario-planner help`
- "What does /break-even-scenario-planner do?"
- "Explain the Break-Even Scenario Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. fixed monthly costs
2. price and per-unit cost
3. realistic sales range

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Compute per-unit margin from price minus unit cost.
2. Divide fixed costs by margin for break-even units.
3. Model cautious, expected, and strong sales scenarios.
4. Name the first lever if cautious scenario misses break-even.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user's inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
BREAK-EVEN SCENARIO PLANNER RESULT
Per-unit margin: <...>
Break-even units: <...>
Three scenarios: <...>
First lever if short: <...>
```

## Honesty rules

- Scenarios show assumptions plainly; break-even math is not a sales guarantee.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Fixed costs $2,000 monthly. Price $50, unit cost $30. Sales range 60 to 160 units.

Output:

```
BREAK-EVEN SCENARIO PLANNER RESULT
Per-unit margin: $50 minus $30 equals $20 per unit
Break-even units: $2,000 divided by $20 equals 100 units monthly
Three scenarios: Cautious 60 units loses $800; expected 110 gains $200; strong 160 gains $1,200
First lever if short: Raise price to $55 or cut fixed costs before chasing volume
```
