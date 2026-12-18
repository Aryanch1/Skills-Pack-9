---
name: Late Payment Escalation Ladder
description: "Builds a late payment escalation ladder: friendly nudge to firm notice, with timing, tone, and pause-work triggers."
author: Aryanmouli Cherupalli
---

# Late Payment Escalation Ladder

Author: Aryanmouli Cherupalli

Theme: Small Business Money Moves

Builds a late payment escalation ladder: friendly nudge to firm notice, with timing, tone, and pause-work triggers.

## How to trigger this skill

**Command style**

- `/late-payment-escalation-ladder`
- `/late-payment-escalation-ladder` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Late Payment Escalation Ladder for this"
- "Builds a late payment escalation ladder: friendly nudge to firm notice, with timing, tone, and pause-work triggers."
- "Run /late-payment-escalation-ladder on my details"

**Help style** - hear what this skill does without running it:

- `/late-payment-escalation-ladder help`
- "What does /late-payment-escalation-ladder do?"
- "Explain the Late Payment Escalation Ladder skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. invoice terms and amounts
2. client relationship value
3. your pause-work policy

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Set reminder steps at due date, plus 7, plus 14, plus 30 days.
2. Write tone per step: friendly, clear, firm, final.
3. Define pause-work and late-fee triggers exactly as your contract states.
4. Add a human call step before anything legal is mentioned.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user's inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
LATE PAYMENT ESCALATION LADDER RESULT
Reminder timeline: <...>
Message tone per step: <...>
Pause and fee triggers: <...>
Human call step: <...>
```

## Honesty rules

- Escalation follows your contract and the law; never threaten what you will not do.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Terms net 14. Client is a repeat customer. Policy: pause work at 30 days late, no late fees.

Output:

```
LATE PAYMENT ESCALATION LADDER RESULT
Reminder timeline: Due date thanks-note, day 7 nudge, day 14 clear ask, day 30 firm notice
Message tone per step: Friendly, helpful, direct, final with consequences stated
Pause and fee triggers: Work pauses at 30 days late per policy; no late fees charged
Human call step: Personal call at day 21 before the firm notice
```
