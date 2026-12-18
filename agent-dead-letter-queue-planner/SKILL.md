---
name: Agent Dead Letter Queue Planner
description: "Designs a dead letter queue for agent tasks that keep failing: retry limits, quarantine, alerts, and human review rhythm."
author: Aryanmouli Cherupalli
---

# Agent Dead Letter Queue Planner

Author: Aryanmouli Cherupalli

Theme: Agent Workflows in the Wild

Designs a dead letter queue for agent tasks that keep failing: retry limits, quarantine, alerts, and human review rhythm.

## How to trigger this skill

**Command style**

- `/agent-dead-letter-queue-planner`
- `/agent-dead-letter-queue-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Agent Dead Letter Queue Planner for this"
- "Designs a dead letter queue for agent tasks that keep failing: retry limits, quarantine, alerts, and human review rhythm."
- "Run /agent-dead-letter-queue-planner on my details"

**Help style** - hear what this skill does without running it:

- `/agent-dead-letter-queue-planner help`
- "What does /agent-dead-letter-queue-planner do?"
- "Explain the Agent Dead Letter Queue Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. task types the agent runs
2. current retry behavior
3. who reviews failures and how often

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Set max retries per task type based on cost and urgency.
2. Define what lands in quarantine: the task, inputs, error, and attempts.
3. Write alert thresholds so one failure whispers and a pattern shouts.
4. Set the review rhythm: daily sweep, weekly root-cause pass.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user's inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
AGENT DEAD LETTER QUEUE PLANNER RESULT
Retry limits by task type: <...>
Quarantine record contents: <...>
Alert thresholds: <...>
Review rhythm: <...>
```

## Honesty rules

- Quarantined tasks are never auto-deleted; a human decides retry, fix, or drop.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Tasks: email sends, report builds, data syncs. Currently retries forever. Owner reviews weekly.

Output:

```
AGENT DEAD LETTER QUEUE PLANNER RESULT
Retry limits by task type: Email 3 tries, reports 2, syncs 5 with backoff
Quarantine record contents: Task ID, inputs, last error, attempt count, first failure time
Alert thresholds: Single failure logged silently; 5 failures in an hour alerts the owner
Review rhythm: Daily 10 minute sweep, weekly root-cause review
```
