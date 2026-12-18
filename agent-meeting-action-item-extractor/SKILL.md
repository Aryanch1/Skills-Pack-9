---
name: Agent Meeting Action Item Extractor
description: "Turns meeting notes or a transcript into owned action items with deadlines, open questions, and decisions separated cleanly."
author: Aryanmouli Cherupalli
---

# Agent Meeting Action Item Extractor

Author: Aryanmouli Cherupalli

Theme: Agent Workflows in the Wild

Turns meeting notes or a transcript into owned action items with deadlines, open questions, and decisions separated cleanly.

## How to trigger this skill

**Command style**

- `/agent-meeting-action-item-extractor`
- `/agent-meeting-action-item-extractor` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Agent Meeting Action Item Extractor for this"
- "Turns meeting notes or a transcript into owned action items with deadlines, open questions, and decisions separated cleanly."
- "Run /agent-meeting-action-item-extractor on my details"

**Help style** - hear what this skill does without running it:

- `/agent-meeting-action-item-extractor help`
- "What does /agent-meeting-action-item-extractor do?"
- "Explain the Agent Meeting Action Item Extractor skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. meeting notes or transcript
2. meeting date and attendees
3. where tasks should be tracked

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Pull out decisions first, worded exactly as agreed.
2. Convert every commitment into owner, task, and deadline; flag missing owners or dates.
3. Separate open questions from actions so nothing vague becomes a task.
4. Order actions by deadline and mark blockers.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user's inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
AGENT MEETING ACTION ITEM EXTRACTOR RESULT
Decisions made: <...>
Action items (owner, task, deadline): <...>
Open questions: <...>
Blockers and missing details: <...>
```

## Honesty rules

- Never assign an owner or deadline nobody stated; mark it unassigned instead.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Notes: Priya will send pricing by Friday. Team agreed to launch beta in March. Someone should check legal. Sam: onboarding doc due next Tuesday.

Output:

```
AGENT MEETING ACTION ITEM EXTRACTOR RESULT
Decisions made: Beta launch in March
Action items (owner, task, deadline): Priya, send pricing, Friday. Sam, onboarding doc, next Tuesday
Open questions: Who checks with legal, and by when?
Blockers and missing details: Legal check has no owner or deadline yet
```
