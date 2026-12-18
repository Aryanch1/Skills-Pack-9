---
name: Family Meal Prep Week Planner
description: "Plans a family meal prep week: two cooking sessions, shared ingredients, lunchbox reuse, and a waste-free shopping list."
author: Aryanmouli Cherupalli
---

# Family Meal Prep Week Planner

Author: Aryanmouli Cherupalli

Theme: Everyday AI Helpers

Plans a family meal prep week: two cooking sessions, shared ingredients, lunchbox reuse, and a waste-free shopping list.

## How to trigger this skill

**Command style**

- `/family-meal-prep-week-planner`
- `/family-meal-prep-week-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Family Meal Prep Week Planner for this"
- "Plans a family meal prep week: two cooking sessions, shared ingredients, lunchbox reuse, and a waste-free shopping list."
- "Run /family-meal-prep-week-planner on my details"

**Help style** - hear what this skill does without running it:

- `/family-meal-prep-week-planner help`
- "What does /family-meal-prep-week-planner do?"
- "Explain the Family Meal Prep Week Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. family size and ages
2. foods loved and refused
3. cooking time available

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Pick five dinners sharing core ingredients to cut waste.
2. Schedule two prep sessions and what each produces.
3. Turn leftovers into lunchboxes with safe storage notes.
4. Build one shopping list grouped by store section.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user's inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
FAMILY MEAL PREP WEEK PLANNER RESULT
Five dinner plan: <...>
Prep session schedule: <...>
Lunchbox reuse: <...>
Shopping list: <...>
```

## Honesty rules

- Food safety rules lead: cooling, storage times, and reheating are stated, never skipped.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Family of four, kids refuse spicy food, 2 hours Sunday and 1 hour Wednesday for prep.

Output:

```
FAMILY MEAL PREP WEEK PLANNER RESULT
Five dinner plan: Roast chicken, chicken pasta, mild tacos, veggie curry, homemade pizza
Prep session schedule: Sunday roast and grains; Wednesday sauces and chopped vegetables
Lunchbox reuse: Roast chicken sandwiches, pasta pots, pizza slices
Shopping list: Grouped produce, proteins, dairy, pantry with quantities
```
