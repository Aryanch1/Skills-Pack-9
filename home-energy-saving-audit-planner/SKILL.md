---
name: Home Energy Saving Audit Planner
description: "Plans a home energy saving audit: biggest users first, quick wins, payback estimates, and comfort guardrails."
author: Aryanmouli Cherupalli
---

# Home Energy Saving Audit Planner

Author: Aryanmouli Cherupalli

Theme: Everyday AI Helpers

Plans a home energy saving audit: biggest users first, quick wins, payback estimates, and comfort guardrails.

## How to trigger this skill

**Command style**

- `/home-energy-saving-audit-planner`
- `/home-energy-saving-audit-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Home Energy Saving Audit Planner for this"
- "Plans a home energy saving audit: biggest users first, quick wins, payback estimates, and comfort guardrails."
- "Run /home-energy-saving-audit-planner on my details"

**Help style** - hear what this skill does without running it:

- `/home-energy-saving-audit-planner help`
- "What does /home-energy-saving-audit-planner do?"
- "Explain the Home Energy Saving Audit Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. home type and heating or cooling
2. recent energy bills if known
3. comfort limits you will not cross

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Rank likely big users: heating, cooling, water heating, always-on devices.
2. List quick wins: seals, thermostat schedule, LED swaps, standby cuts.
3. Estimate payback per change with assumptions shown.
4. Set comfort guardrails so savings never mean misery.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user's inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
HOME ENERGY SAVING AUDIT PLANNER RESULT
Biggest users ranked: <...>
Quick wins list: <...>
Payback estimates: <...>
Comfort guardrails: <...>
```

## Honesty rules

- Savings estimates show their math and assumptions; actual bills vary by weather and habits.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Two bedroom apartment, electric heating, bills high in winter, will not go below 19 degrees indoors.

Output:

```
HOME ENERGY SAVING AUDIT PLANNER RESULT
Biggest users ranked: Electric heating first, water heating second, standby devices third
Quick wins list: Door seals, thermostat schedule, shorter showers, standby power strips
Payback estimates: Seals pay back in one winter month at assumed usage; strips in two months
Comfort guardrails: Indoor minimum 19 degrees, bedroom warmth protected
```
