---
name: Review Signal Summary Builder
description: "Summarizes review signals AI answers rely on: recurring praise, recurring complaints, and the phrases worth echoing honestly."
author: Aryanmouli Cherupalli
---

# Review Signal Summary Builder

Author: Aryanmouli Cherupalli

Theme: AI Search and GEO Visibility

Summarizes review signals AI answers rely on: recurring praise, recurring complaints, and the phrases worth echoing honestly.

## How to trigger this skill

**Command style**

- `/review-signal-summary-builder`
- `/review-signal-summary-builder` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Review Signal Summary Builder for this"
- "Summarizes review signals AI answers rely on: recurring praise, recurring complaints, and the phrases worth echoing honestly."
- "Run /review-signal-summary-builder on my details"

**Help style** - hear what this skill does without running it:

- `/review-signal-summary-builder help`
- "What does /review-signal-summary-builder do?"
- "Explain the Review Signal Summary Builder skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. review text or rating summary
2. product or service
3. time period covered

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Cluster praise into themes with counts.
2. Cluster complaints the same way, separating fixable from taste.
3. Note exact phrases customers repeat that describe real strengths.
4. Recommend responses and fixes ranked by complaint frequency.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user's inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
REVIEW SIGNAL SUMMARY BUILDER RESULT
Praise themes: <...>
Complaint themes: <...>
Phrases worth echoing: <...>
Fixes ranked: <...>
```

## Honesty rules

- Summaries reflect the reviews given; cherry-picking only praise is dishonest.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: 200 reviews for a coffee subscription: praise freshness and delivery speed, complaints about pausing being hard.

Output:

```
REVIEW SIGNAL SUMMARY BUILDER RESULT
Praise themes: Freshness mentioned most, fast delivery second, gift packaging third
Complaint themes: Hard to pause subscription, occasional stale bag, slow support replies
Phrases worth echoing: Tastes freshly roasted, arrives before I run out
Fixes ranked: One-click pause first, support response time second
```
