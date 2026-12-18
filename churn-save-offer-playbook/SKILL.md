---
name: Churn Save Offer Playbook
description: "Writes a churn save playbook: cancel-reason branches, honest save offers, and when to let a customer go gracefully."
author: Aryanmouli Cherupalli
---

# Churn Save Offer Playbook

Author: Aryanmouli Cherupalli

Theme: Small Business Money Moves

Writes a churn save playbook: cancel-reason branches, honest save offers, and when to let a customer go gracefully.

## How to trigger this skill

**Command style**

- `/churn-save-offer-playbook`
- `/churn-save-offer-playbook` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Churn Save Offer Playbook for this"
- "Writes a churn save playbook: cancel-reason branches, honest save offers, and when to let a customer go gracefully."
- "Run /churn-save-offer-playbook on my details"

**Help style** - hear what this skill does without running it:

- `/churn-save-offer-playbook help`
- "What does /churn-save-offer-playbook do?"
- "Explain the Churn Save Offer Playbook skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. product and price
2. top cancel reasons
3. offers you can afford

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Branch by cancel reason: price, not using, missing feature, switching.
2. Match each branch to one honest save offer, like pause or downgrade.
3. Write the exit gracefully path with data export and return door open.
4. Set guardrails: no dark patterns, cancel stays one click.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user's inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
CHURN SAVE OFFER PLAYBOOK RESULT
Reason branches: <...>
Save offers matched: <...>
Graceful exit path: <...>
Guardrails: <...>
```

## Honesty rules

- Saving a customer never means trapping them; cancel stays easy and honest.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: SaaS $29 monthly. Cancels: too expensive, not using it, missing reports. Can offer pause or $19 lite plan.

Output:

```
CHURN SAVE OFFER PLAYBOOK RESULT
Reason branches: Price, inactivity, missing feature, competitor switch
Save offers matched: Price gets lite plan; inactivity gets 2 month pause; missing feature gets roadmap honesty
Graceful exit path: Export data in one click, account kept 90 days for return
Guardrails: Cancel button always visible, one save screen maximum
```
