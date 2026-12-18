---
name: Conversational FAQ Answer Writer
description: "Writes FAQ answers the way AI answers quote them: direct first sentence, supporting detail, and no marketing fluff."
author: Aryanmouli Cherupalli
---

# Conversational FAQ Answer Writer

Author: Aryanmouli Cherupalli

Theme: AI Search and GEO Visibility

Writes FAQ answers the way AI answers quote them: direct first sentence, supporting detail, and no marketing fluff.

## How to trigger this skill

**Command style**

- `/conversational-faq-answer-writer`
- `/conversational-faq-answer-writer` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Conversational FAQ Answer Writer for this"
- "Writes FAQ answers the way AI answers quote them: direct first sentence, supporting detail, and no marketing fluff."
- "Run /conversational-faq-answer-writer on my details"

**Help style** - hear what this skill does without running it:

- `/conversational-faq-answer-writer help`
- "What does /conversational-faq-answer-writer do?"
- "Explain the Conversational FAQ Answer Writer skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. real customer questions
2. facts and policies behind each answer
3. tone of the brand

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Answer in the first sentence, completely, before any detail.
2. Add one supporting fact or number the user gave you.
3. Cut fluff words and sales claims AI answers ignore anyway.
4. End with the next step only when one truly exists.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user's inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
CONVERSATIONAL FAQ ANSWER WRITER RESULT
Rewritten answers: <...>
Facts used: <...>
Fluff removed: <...>
Next steps added: <...>
```

## Honesty rules

- FAQ answers state policy as it is; never soften a no into a maybe.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Q: Do you ship internationally? Policy: US and Canada only, 3 to 5 days. Q: Refunds? 30 days, unused.

Output:

```
CONVERSATIONAL FAQ ANSWER WRITER RESULT
Rewritten answers: We ship to the US and Canada only, delivery in 3 to 5 business days. Refunds run 30 days on unused items
Facts used: Shipping regions, delivery window, refund window and condition
Fluff removed: World-class, hassle-free, and other unverifiable claims
Next steps added: Contact support to start a refund
```
