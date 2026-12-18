---
name: Agent Night Shift Briefing Writer
description: "Writes the morning briefing an overnight agent leaves: what finished, what failed, what needs a human, in five minutes of reading."
author: Aryanmouli Cherupalli
---

# Agent Night Shift Briefing Writer

Author: Aryanmouli Cherupalli

Theme: Agent Workflows in the Wild

Writes the morning briefing an overnight agent leaves: what finished, what failed, what needs a human, in five minutes of reading.

## How to trigger this skill

**Command style**

- `/agent-night-shift-briefing-writer`
- `/agent-night-shift-briefing-writer` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Agent Night Shift Briefing Writer for this"
- "Writes the morning briefing an overnight agent leaves: what finished, what failed, what needs a human, in five minutes of reading."
- "Run /agent-night-shift-briefing-writer on my details"

**Help style** - hear what this skill does without running it:

- `/agent-night-shift-briefing-writer help`
- "What does /agent-night-shift-briefing-writer do?"
- "Explain the Agent Night Shift Briefing Writer skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. overnight tasks the agent runs
2. where results and logs live
3. decisions only a human may make

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Sort overnight results into done, failed, and waiting-on-human.
2. Lead with anything time-sensitive or money-related.
3. Attach proof links or references for every done item.
4. End with the single most important decision needed today.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user's inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
AGENT NIGHT SHIFT BRIEFING WRITER RESULT
Done overnight (with proof): <...>
Failed or retried: <...>
Waiting on a human: <...>
Top decision for today: <...>
```

## Honesty rules

- A briefing reports failures plainly; a quiet night is stated, never padded.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Overnight: price checks done, one report failed twice, a supplier reply needs approval. Results in shared folder.

Output:

```
AGENT NIGHT SHIFT BRIEFING WRITER RESULT
Done overnight (with proof): Price checks for 12 items, sheet updated, link attached
Failed or retried: Weekly report failed twice on a missing data file
Waiting on a human: Supplier reply drafted, needs approval before sending
Top decision for today: Approve or edit the supplier reply before noon
```
