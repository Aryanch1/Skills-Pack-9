---
name: Home Maintenance Calendar Planner
description: "Builds a home maintenance calendar: seasonal tasks, filter and battery cycles, and a budget line for surprises."
author: Aryanmouli Cherupalli
---

# Home Maintenance Calendar Planner

Author: Aryanmouli Cherupalli

Theme: Everyday AI Helpers

Builds a home maintenance calendar: seasonal tasks, filter and battery cycles, and a budget line for surprises.

## How to trigger this skill

**Command style**

- `/home-maintenance-calendar-planner`
- `/home-maintenance-calendar-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Home Maintenance Calendar Planner for this"
- "Builds a home maintenance calendar: seasonal tasks, filter and battery cycles, and a budget line for surprises."
- "Run /home-maintenance-calendar-planner on my details"

**Help style** - hear what this skill does without running it:

- `/home-maintenance-calendar-planner help`
- "What does /home-maintenance-calendar-planner do?"
- "Explain the Home Maintenance Calendar Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. home type and age
2. systems: heating, cooling, plumbing
3. tasks you already do

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. List seasonal tasks for spring, summer, autumn, winter.
2. Add recurring cycles: filters, smoke alarm batteries, gutter cleaning.
3. Mark tasks to hire out versus do yourself with rough cost notes.
4. Set a monthly reserve for surprise repairs.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user's inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
HOME MAINTENANCE CALENDAR PLANNER RESULT
Seasonal task list: <...>
Recurring cycles: <...>
Hire-out versus DIY: <...>
Repair reserve: <...>
```

## Honesty rules

- Maintenance planning is general guidance; gas, electrical, and structural work belongs to licensed pros.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Three bedroom house, gas heating, central cooling, gutters clog yearly, filters rarely changed.

Output:

```
HOME MAINTENANCE CALENDAR PLANNER RESULT
Seasonal task list: Spring gutters and cooling check, autumn heating service, winter pipe insulation check
Recurring cycles: Filters every 2 months, alarm batteries yearly, gutters twice a year
Hire-out versus DIY: Heating service hired out; filters and batteries DIY
Repair reserve: Set aside $150 monthly for surprises
```
