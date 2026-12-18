---
name: Receipt Expense Organizer
description: "Organizes business receipts into tax-ready categories: naming, category rules, missing-receipt flags, and monthly totals."
author: Aryanmouli Cherupalli
---

# Receipt Expense Organizer

Author: Aryanmouli Cherupalli

Theme: Small Business Money Moves

Organizes business receipts into tax-ready categories: naming, category rules, missing-receipt flags, and monthly totals.

## How to trigger this skill

**Command style**

- `/receipt-expense-organizer`
- `/receipt-expense-organizer` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Receipt Expense Organizer for this"
- "Organizes business receipts into tax-ready categories: naming, category rules, missing-receipt flags, and monthly totals."
- "Run /receipt-expense-organizer on my details"

**Help style** - hear what this skill does without running it:

- `/receipt-expense-organizer help`
- "What does /receipt-expense-organizer do?"
- "Explain the Receipt Expense Organizer skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. receipt list or descriptions
2. expense categories you use
3. tax or accounting period

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Name each receipt with date, vendor, and amount.
2. Assign categories by rule, flagging ambiguous ones for review.
3. Flag expenses over your threshold with no receipt attached.
4. Total by category and month for the accountant.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user's inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
RECEIPT EXPENSE ORGANIZER RESULT
Naming pattern applied: <...>
Category totals: <...>
Missing receipt flags: <...>
Ambiguous items for review: <...>
```

## Honesty rules

- Organizing receipts is bookkeeping help, not tax advice; your accountant decides deductibility.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Receipts: software $49, train ticket $86, team lunch $120, mystery card charge $210 no receipt.

Output:

```
RECEIPT EXPENSE ORGANIZER RESULT
Naming pattern applied: 2026-12-01_software_49.pdf style for every receipt
Category totals: Software $49, travel $86, meals $120
Missing receipt flags: $210 card charge has no receipt, flagged
Ambiguous items for review: Team lunch, confirm business purpose note
```
