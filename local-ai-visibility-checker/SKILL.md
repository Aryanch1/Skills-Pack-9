---
name: Local AI Visibility Checker
description: "Checks how AI answers recommend a local business: near-me prompts, hours and services accuracy, and review signals."
author: Aryanmouli Cherupalli
---

# Local AI Visibility Checker

Author: Aryanmouli Cherupalli

Theme: AI Search and GEO Visibility

Checks how AI answers recommend a local business: near-me prompts, hours and services accuracy, and review signals.

## How to trigger this skill

**Command style**

- `/local-ai-visibility-checker`
- `/local-ai-visibility-checker` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Local AI Visibility Checker for this"
- "Checks how AI answers recommend a local business: near-me prompts, hours and services accuracy, and review signals."
- "Run /local-ai-visibility-checker on my details"

**Help style** - hear what this skill does without running it:

- `/local-ai-visibility-checker help`
- "What does /local-ai-visibility-checker do?"
- "Explain the Local AI Visibility Checker skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. business name, type, and city
2. services and hours
3. nearby competitors

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Test near-me and best-in-city prompts for the category.
2. Verify AI answers state hours, services, and location correctly.
3. Compare review counts and themes against named competitors.
4. List fixes: profile updates, service pages, review requests.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user's inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
LOCAL AI VISIBILITY CHECKER RESULT
Prompts tested: <...>
Accuracy findings: <...>
Competitor comparison: <...>
Fix list: <...>
```

## Honesty rules

- Visibility work fixes real information; fake reviews are never part of the plan.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Dental clinic in Austin, open Saturdays, services include implants. Two rival clinics named often.

Output:

```
LOCAL AI VISIBILITY CHECKER RESULT
Prompts tested: Best dentist in Austin, Dentist open Saturday near me, Implant cost Austin
Accuracy findings: Saturday hours missing from answers; implant service not mentioned
Competitor comparison: Rivals named first, both highlight Saturday hours and review counts
Fix list: Update profiles with Saturday hours, add implant service page, ask happy patients for reviews
```
