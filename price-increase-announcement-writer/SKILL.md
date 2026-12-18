---
name: Price Increase Announcement Writer
description: "Writes a price increase announcement customers respect: reason, notice period, grandfathering, and FAQ answers."
author: Aryanmouli Cherupalli
---

# Price Increase Announcement Writer

Author: Aryanmouli Cherupalli

Theme: Small Business Money Moves

Writes a price increase announcement customers respect: reason, notice period, grandfathering, and FAQ answers.

## How to trigger this skill

**Command style**

- `/price-increase-announcement-writer`
- `/price-increase-announcement-writer` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Price Increase Announcement Writer for this"
- "Writes a price increase announcement customers respect: reason, notice period, grandfathering, and FAQ answers."
- "Run /price-increase-announcement-writer on my details"

**Help style** - hear what this skill does without running it:

- `/price-increase-announcement-writer help`
- "What does /price-increase-announcement-writer do?"
- "Explain the Price Increase Announcement Writer skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. old and new prices
2. reason for the increase
3. notice period and grandfather rules

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Lead with thanks and the change in one clear sentence.
2. Give the honest reason: costs, quality, or scope added.
3. State who is grandfathered and until when.
4. Answer the three questions customers will ask first.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user's inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
PRICE INCREASE ANNOUNCEMENT WRITER RESULT
Announcement draft: <...>
Reason stated: <...>
Grandfathering terms: <...>
FAQ answers: <...>
```

## Honesty rules

- Reasons given must be the real reasons; never blame costs that did not rise.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Cleaning service $80 to $90 per visit, wages and supplies up, 30 day notice, loyal clients keep $85 for 3 months.

Output:

```
PRICE INCREASE ANNOUNCEMENT WRITER RESULT
Announcement draft: Thank you for trusting us; from next month visits move from $80 to $90
Reason stated: Higher wages for our cleaners and rising supply costs
Grandfathering terms: Clients with us over a year pay $85 for three more months
FAQ answers: When it starts, how to pause, whether quality or crew changes
```
