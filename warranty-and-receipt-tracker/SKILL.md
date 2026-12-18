---
name: Warranty and Receipt Tracker
description: "Builds a warranty and receipt tracker: purchase records, expiry alerts, claim steps, and proof photos to keep."
author: Aryanmouli Cherupalli
---

# Warranty and Receipt Tracker

Author: Aryanmouli Cherupalli

Theme: Everyday AI Helpers

Builds a warranty and receipt tracker: purchase records, expiry alerts, claim steps, and proof photos to keep.

## How to trigger this skill

**Command style**

- `/warranty-and-receipt-tracker`
- `/warranty-and-receipt-tracker` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Warranty and Receipt Tracker for this"
- "Builds a warranty and receipt tracker: purchase records, expiry alerts, claim steps, and proof photos to keep."
- "Run /warranty-and-receipt-tracker on my details"

**Help style** - hear what this skill does without running it:

- `/warranty-and-receipt-tracker help`
- "What does /warranty-and-receipt-tracker do?"
- "Explain the Warranty and Receipt Tracker skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. big purchases and dates
2. warranty lengths if known
3. where receipts live now

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Log each item with purchase date, price, and warranty end.
2. Set alerts 30 days before warranty expiry.
3. Write claim steps per item: who to contact, proof needed.
4. Note serial numbers and photo proof to store safely.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user's inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
WARRANTY AND RECEIPT TRACKER RESULT
Tracker entries: <...>
Expiry alerts: <...>
Claim steps: <...>
Proof to store: <...>
```

## Honesty rules

- Tracker records what documents say; warranty terms themselves decide coverage.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Washer bought 2024 with 5 year warranty, TV 2025 with 2 years, receipts scattered in email.

Output:

```
WARRANTY AND RECEIPT TRACKER RESULT
Tracker entries: Washer 2024 warranty to 2029; TV 2025 warranty to 2027
Expiry alerts: Reminder 30 days before each warranty ends
Claim steps: Washer via manufacturer line with receipt and serial; TV via retailer first
Proof to store: Receipt PDFs, serial photos, delivery notes in one folder
```
