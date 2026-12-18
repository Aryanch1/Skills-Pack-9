---
name: Weekly Cash Flow Forecaster
description: "Forecasts weekly cash flow for a small business: expected in, expected out, low weeks flagged, and levers to pull."
author: Aryanmouli Cherupalli
---

# Weekly Cash Flow Forecaster

Author: Aryanmouli Cherupalli

Theme: Small Business Money Moves

Forecasts weekly cash flow for a small business: expected in, expected out, low weeks flagged, and levers to pull.

## How to trigger this skill

**Command style**

- `/weekly-cash-flow-forecaster`
- `/weekly-cash-flow-forecaster` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Weekly Cash Flow Forecaster for this"
- "Forecasts weekly cash flow for a small business: expected in, expected out, low weeks flagged, and levers to pull."
- "Run /weekly-cash-flow-forecaster on my details"

**Help style** - hear what this skill does without running it:

- `/weekly-cash-flow-forecaster help`
- "What does /weekly-cash-flow-forecaster do?"
- "Explain the Weekly Cash Flow Forecaster skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. current cash balance
2. expected income by week
3. fixed and variable expenses

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Lay out eight weeks of expected inflows with confidence levels.
2. Subtract fixed costs first, then variable costs.
3. Flag weeks where balance dips below your safety floor.
4. Name levers: invoice earlier, delay a purchase, negotiate terms.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user's inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
WEEKLY CASH FLOW FORECASTER RESULT
Eight week outlook: <...>
Low weeks flagged: <...>
Safety floor check: <...>
Levers to pull: <...>
```

## Honesty rules

- A forecast is a plan with assumptions shown, never a promise of cash.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Balance $8,000. Income about $3,000 weekly, rent $2,500 in week 3, payroll $2,200 every two weeks.

Output:

```
WEEKLY CASH FLOW FORECASTER RESULT
Eight week outlook: Steady near $8,000 to $9,000 except week 3 dip
Low weeks flagged: Week 3, rent and payroll land together, balance near $4,300
Safety floor check: Stays above the $3,000 floor if income holds
Levers to pull: Invoice week 2 clients early; delay the equipment purchase to week 5
```
