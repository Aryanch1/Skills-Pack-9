---
name: Tax Document Readiness Checklist
description: "Builds a tax document readiness checklist for freelancers and small businesses: income forms, expenses, and deadlines to confirm."
author: Aryanmouli Cherupalli
---

# Tax Document Readiness Checklist

Author: Aryanmouli Cherupalli

Theme: Small Business Money Moves

Builds a tax document readiness checklist for freelancers and small businesses: income forms, expenses, and deadlines to confirm.

## How to trigger this skill

**Command style**

- `/tax-document-readiness-checklist`
- `/tax-document-readiness-checklist` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Tax Document Readiness Checklist for this"
- "Builds a tax document readiness checklist for freelancers and small businesses: income forms, expenses, and deadlines to confirm."
- "Run /tax-document-readiness-checklist on my details"

**Help style** - hear what this skill does without running it:

- `/tax-document-readiness-checklist help`
- "What does /tax-document-readiness-checklist do?"
- "Explain the Tax Document Readiness Checklist skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. income sources this year
2. business structure
3. accountant or filing method

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. List income documents expected per source.
2. List expense records to gather by category.
3. Add asset, loan, and payroll documents if they apply.
4. Mark deadlines to confirm with your accountant or official source.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user's inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
TAX DOCUMENT READINESS CHECKLIST RESULT
Income documents: <...>
Expense records: <...>
Other documents: <...>
Deadlines to confirm: <...>
```

## Honesty rules

- This checklist organizes paperwork; it is not tax advice and deadlines must be verified officially.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Freelancer with two clients, one platform income, home office, no employees, uses an accountant.

Output:

```
TAX DOCUMENT READINESS CHECKLIST RESULT
Income documents: Forms from both clients plus platform income summary
Expense records: Software, home office costs, mileage log, equipment receipts
Other documents: Bank statements, estimated tax payment confirmations
Deadlines to confirm: Filing and estimate dates with accountant
```
