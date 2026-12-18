---
name: AI Shopping Answer Readiness Checker
description: "Checks whether a product is ready to be recommended by AI shopping answers: specs, price clarity, comparisons, and policy facts."
author: Aryanmouli Cherupalli
---

# AI Shopping Answer Readiness Checker

Author: Aryanmouli Cherupalli

Theme: AI Search and GEO Visibility

Checks whether a product is ready to be recommended by AI shopping answers: specs, price clarity, comparisons, and policy facts.

## How to trigger this skill

**Command style**

- `/ai-shopping-answer-readiness-checker`
- `/ai-shopping-answer-readiness-checker` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use AI Shopping Answer Readiness Checker for this"
- "Checks whether a product is ready to be recommended by AI shopping answers: specs, price clarity, comparisons, and policy facts."
- "Run /ai-shopping-answer-readiness-checker on my details"

**Help style** - hear what this skill does without running it:

- `/ai-shopping-answer-readiness-checker help`
- "What does /ai-shopping-answer-readiness-checker do?"
- "Explain the AI Shopping Answer Readiness Checker skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. product page details
2. price and shipping policy
3. top competitor products

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Verify core specs are stated plainly where answers can lift them.
2. Check price, shipping, and returns are unambiguous and current.
3. Write the honest comparison points versus named competitors.
4. Flag missing facts AI answers would guess at, like warranty or compatibility.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user's inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
AI SHOPPING ANSWER READINESS CHECKER RESULT
Spec clarity findings: <...>
Price and policy check: <...>
Comparison points: <...>
Missing facts to publish: <...>
```

## Honesty rules

- Readiness means publishing true facts clearly, never gaming answers with false claims.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Product: ergonomic chair, $349, free shipping, 5 year warranty. Compatibility with standing desks unstated.

Output:

```
AI SHOPPING ANSWER READINESS CHECKER RESULT
Spec clarity findings: Dimensions and weight limit present; desk height range missing
Price and policy check: $349 with free shipping stated; returns window buried in footer
Comparison points: Longer warranty than rival, heavier frame, fewer color options
Missing facts to publish: Standing desk compatibility and returns window on the product page
```
