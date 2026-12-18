---
name: Agent Voice Call Outcome Logger
description: "Designs the outcome log an AI voice agent fills after every call: result, promises made, follow-ups, and escalation flags."
author: Aryanmouli Cherupalli
---

# Agent Voice Call Outcome Logger

Author: Aryanmouli Cherupalli

Theme: Agent Workflows in the Wild

Designs the outcome log an AI voice agent fills after every call: result, promises made, follow-ups, and escalation flags.

## How to trigger this skill

**Command style**

- `/agent-voice-call-outcome-logger`
- `/agent-voice-call-outcome-logger` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Agent Voice Call Outcome Logger for this"
- "Designs the outcome log an AI voice agent fills after every call: result, promises made, follow-ups, and escalation flags."
- "Run /agent-voice-call-outcome-logger on my details"

**Help style** - hear what this skill does without running it:

- `/agent-voice-call-outcome-logger help`
- "What does /agent-voice-call-outcome-logger do?"
- "Explain the Agent Voice Call Outcome Logger skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. what the voice agent calls about
2. possible call outcomes
3. systems the log feeds, like a CRM or sheet

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Define outcome codes that cover success, refusal, no-answer, and wrong person.
2. List promises the agent may make and promises it must never make.
3. Set follow-up fields: who acts, by when, through which channel.
4. Add escalation flags for anger, legal mentions, or vulnerable callers.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user's inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
AGENT VOICE CALL OUTCOME LOGGER RESULT
Outcome codes: <...>
Promises allowed and banned: <...>
Follow-up fields: <...>
Escalation flags: <...>
```

## Honesty rules

- A call log records what was said; it never invents consent the caller did not give.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Agent confirms delivery appointments. Outcomes: confirmed, reschedule, cancel, no answer. Log feeds a sheet.

Output:

```
AGENT VOICE CALL OUTCOME LOGGER RESULT
Outcome codes: CONFIRMED, RESCHEDULE, CANCEL, NO_ANSWER, WRONG_PERSON
Promises allowed and banned: May promise a callback window. Never promise refunds or exact arrival times
Follow-up fields: Owner, action, due time, channel
Escalation flags: Caller disputes a charge, mentions a lawyer, or sounds distressed
```
