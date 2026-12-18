---
name: Balcony Garden Season Planner
description: "Plans a balcony garden season: sun-matched plants, pot sizes, watering rhythm, and a harvest calendar."
author: Aryanmouli Cherupalli
---

# Balcony Garden Season Planner

Author: Aryanmouli Cherupalli

Theme: Everyday AI Helpers

Plans a balcony garden season: sun-matched plants, pot sizes, watering rhythm, and a harvest calendar.

## How to trigger this skill

**Command style**

- `/balcony-garden-season-planner`
- `/balcony-garden-season-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Balcony Garden Season Planner for this"
- "Plans a balcony garden season: sun-matched plants, pot sizes, watering rhythm, and a harvest calendar."
- "Run /balcony-garden-season-planner on my details"

**Help style** - hear what this skill does without running it:

- `/balcony-garden-season-planner help`
- "What does /balcony-garden-season-planner do?"
- "Explain the Balcony Garden Season Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. balcony sun hours and direction
2. space and pot budget
3. vegetables or herbs you actually eat

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Match plants to real sun hours, not hopes.
2. Size pots and soil per plant with drainage notes.
3. Set watering rhythm by pot size and season heat.
4. Map sowing to harvest weeks so something is always coming.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user's inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
BALCONY GARDEN SEASON PLANNER RESULT
Plant picks by sun: <...>
Pots and soil plan: <...>
Watering rhythm: <...>
Harvest calendar: <...>
```

## Honesty rules

- Plant advice follows your climate basics; local frost dates should be checked before sowing.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: South balcony, 6 sun hours, space for 8 pots, love tomatoes, basil, chillies.

Output:

```
BALCONY GARDEN SEASON PLANNER RESULT
Plant picks by sun: Tomatoes and chillies in the sunniest spots, basil beside them
Pots and soil plan: Large pots for tomatoes, medium for chillies, herb trough for basil, drainage holes required
Watering rhythm: Daily in heat for small pots, every other day for large, morning watering
Harvest calendar: Basil from early summer, chillies mid, tomatoes late summer
```
