---
name: Agent Form Fill Verification Checklist
description: "Builds a verification checklist for agents that fill forms: source data mapping, read-back before submit, and confirmation capture."
author: Aryanmouli Cherupalli
---

# Agent Form Fill Verification Checklist

Author: Aryanmouli Cherupalli

Theme: Agent Workflows in the Wild

Builds a verification checklist for agents that fill forms: source data mapping, read-back before submit, and confirmation capture.

## How to trigger this skill

**Command style**

- `/agent-form-fill-verification-checklist`
- `/agent-form-fill-verification-checklist` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Agent Form Fill Verification Checklist for this"
- "Builds a verification checklist for agents that fill forms: source data mapping, read-back before submit, and confirmation capture."
- "Run /agent-form-fill-verification-checklist on my details"

**Help style** - hear what this skill does without running it:

- `/agent-form-fill-verification-checklist help`
- "What does /agent-form-fill-verification-checklist do?"
- "Explain the Agent Form Fill Verification Checklist skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. the form and its fields
2. where each answer comes from
3. which fields are sensitive or legally binding

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Map every field to its source of truth; flag fields with no source.
2. Mark sensitive fields that need human eyes before submit.
3. Add a read-back step: the agent shows all values before pressing submit.
4. Define confirmation capture: reference number, screenshot, or email receipt.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user's inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
AGENT FORM FILL VERIFICATION CHECKLIST RESULT
Field to source map: <...>
Fields needing human check: <...>
Read-back step: <...>
Confirmation capture: <...>
```

## Honesty rules

- Never guess an answer for a form field; a blank flagged honestly beats a confident invention.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Vendor onboarding form: company name, tax ID, bank details, contact email. Sources: company record sheet.

Output:

```
AGENT FORM FILL VERIFICATION CHECKLIST RESULT
Field to source map: Company name and email from record sheet; tax ID and bank details from finance file
Fields needing human check: Tax ID and bank details before submit
Read-back step: Agent lists every entered value and waits for approval
Confirmation capture: Save submission reference number and confirmation email
```
