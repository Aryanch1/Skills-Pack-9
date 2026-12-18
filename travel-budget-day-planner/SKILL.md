---
name: Travel Budget Day Planner
description: "Plans a travel day budget: transport, food, sights, and buffer, with free alternatives for every paid stop."
author: Aryanmouli Cherupalli
---

# Travel Budget Day Planner

Author: Aryanmouli Cherupalli

Theme: Everyday AI Helpers

Plans a travel day budget: transport, food, sights, and buffer, with free alternatives for every paid stop.

## How to trigger this skill

**Command style**

- `/travel-budget-day-planner`
- `/travel-budget-day-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Travel Budget Day Planner for this"
- "Plans a travel day budget: transport, food, sights, and buffer, with free alternatives for every paid stop."
- "Run /travel-budget-day-planner on my details"

**Help style** - hear what this skill does without running it:

- `/travel-budget-day-planner help`
- "What does /travel-budget-day-planner do?"
- "Explain the Travel Budget Day Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. city and trip length
2. total budget and currency
3. must-see list

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Split the budget into transport, food, sights, and buffer shares.
2. Build each day around one paid highlight plus free fillers.
3. Price the must-sees from figures the user provides or flag to check.
4. Add a splurge rule so one treat does not break the trip.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user's inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
TRAVEL BUDGET DAY PLANNER RESULT
Budget split: <...>
Day plan shape: <...>
Must-see costs: <...>
Splurge rule: <...>
```

## Honesty rules

- Prices are only as good as the figures given; flag anything that needs a live check.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Lisbon, 4 days, budget 600 euros, must-see tram ride and castle, love food markets.

Output:

```
TRAVEL BUDGET DAY PLANNER RESULT
Budget split: Transport 15 percent, food 40, sights 25, buffer 20
Day plan shape: One paid highlight daily, viewpoints and markets as free fillers
Must-see costs: Tram and castle prices to confirm on official sites before travel
Splurge rule: One special dinner allowed if buffer stays above 10 percent
```
