---
name: AI Answer Accuracy Correction Kit
description: "Builds a correction kit when AI answers state wrong facts about you: evidence pack, publisher outreach, and monitoring."
author: Aryanmouli Cherupalli
---

# AI Answer Accuracy Correction Kit

Author: Aryanmouli Cherupalli

Theme: AI Search and GEO Visibility

Builds a correction kit when AI answers state wrong facts about you: evidence pack, publisher outreach, and monitoring.

## How to trigger this skill

**Command style**

- `/ai-answer-accuracy-correction-kit`
- `/ai-answer-accuracy-correction-kit` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use AI Answer Accuracy Correction Kit for this"
- "Builds a correction kit when AI answers state wrong facts about you: evidence pack, publisher outreach, and monitoring."
- "Run /ai-answer-accuracy-correction-kit on my details"

**Help style** - hear what this skill does without running it:

- `/ai-answer-accuracy-correction-kit help`
- "What does /ai-answer-accuracy-correction-kit do?"
- "Explain the AI Answer Accuracy Correction Kit skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. the wrong claim and where it appears
2. the correct fact with proof
3. pages you control

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Document the wrong claim with date, prompt, and screenshot note.
2. Assemble proof: official page, document, or announcement stating the truth.
3. Fix your own pages first so answers have a correct source to lift.
4. Write polite correction requests to sites repeating the error.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user's inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
AI ANSWER ACCURACY CORRECTION KIT RESULT
Wrong claim record: <...>
Proof pack: <...>
Own-page fixes: <...>
Correction requests: <...>
```

## Honesty rules

- Corrections ask for accuracy with evidence; threats and pressure are off the table.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: AI answers say your app costs $20 monthly; real price $12 since January, pricing page proves it.

Output:

```
AI ANSWER ACCURACY CORRECTION KIT RESULT
Wrong claim record: Price stated as $20 in answers to pricing prompts, logged with dates
Proof pack: Current pricing page and January price-change announcement
Own-page fixes: Add explicit price sentence to homepage and FAQ
Correction requests: Two review sites listing $20 get a polite update request with proof link
```
