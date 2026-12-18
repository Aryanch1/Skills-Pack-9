---
name: Agent Undo and Replay Planner
description: "Plans undo and replay for agent actions: what can be reversed, snapshots to take first, and how to redo safely."
author: Aryanmouli Cherupalli
---

# Agent Undo and Replay Planner

Author: Aryanmouli Cherupalli

Theme: Agent Workflows in the Wild

Plans undo and replay for agent actions: what can be reversed, snapshots to take first, and how to redo safely.

## How to trigger this skill

**Command style**

- `/agent-undo-and-replay-planner`
- `/agent-undo-and-replay-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Agent Undo and Replay Planner for this"
- "Plans undo and replay for agent actions: what can be reversed, snapshots to take first, and how to redo safely."
- "Run /agent-undo-and-replay-planner on my details"

**Help style** - hear what this skill does without running it:

- `/agent-undo-and-replay-planner help`
- "What does /agent-undo-and-replay-planner do?"
- "Explain the Agent Undo and Replay Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. actions the agent performs
2. systems those actions touch
3. how far back undo must reach

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Classify each action reversible, compensatable, or irreversible.
2. Define snapshots or backups taken before risky actions.
3. Write the undo steps per action and who may trigger them.
4. Add replay rules: re-running a task must not double-send, double-charge, or double-post.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user's inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
AGENT UNDO AND REPLAY PLANNER RESULT
Action reversibility map: <...>
Snapshots before action: <...>
Undo steps and authority: <...>
Replay safety rules: <...>
```

## Honesty rules

- Irreversible actions get an approval gate; undo planning never pretends they are safe.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Agent sends emails, updates CRM records, posts social updates. Undo window: 24 hours.

Output:

```
AGENT UNDO AND REPLAY PLANNER RESULT
Action reversibility map: CRM updates reversible; emails compensatable with a correction; social posts deletable but screenshots may exist
Snapshots before action: Save prior CRM values before every update
Undo steps and authority: Owner can undo CRM changes within 24 hours; corrections need owner approval
Replay safety rules: Each send carries a unique task ID checked before any resend
```
