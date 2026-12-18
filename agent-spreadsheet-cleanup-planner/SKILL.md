---
name: Agent Spreadsheet Cleanup Planner
description: "Plans a safe spreadsheet cleanup for an agent: duplicate rules, format fixes, backup first, and a change log."
author: Aryanmouli Cherupalli
---

# Agent Spreadsheet Cleanup Planner

Author: Aryanmouli Cherupalli

Theme: Agent Workflows in the Wild

Plans a safe spreadsheet cleanup for an agent: duplicate rules, format fixes, backup first, and a change log.

## How to trigger this skill

**Command style**

- `/agent-spreadsheet-cleanup-planner`
- `/agent-spreadsheet-cleanup-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Agent Spreadsheet Cleanup Planner for this"
- "Plans a safe spreadsheet cleanup for an agent: duplicate rules, format fixes, backup first, and a change log."
- "Run /agent-spreadsheet-cleanup-planner on my details"

**Help style** - hear what this skill does without running it:

- `/agent-spreadsheet-cleanup-planner help`
- "What does /agent-spreadsheet-cleanup-planner do?"
- "Explain the Agent Spreadsheet Cleanup Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. what the spreadsheet contains
2. known messes: duplicates, blanks, mixed formats
3. columns that must never change

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Inventory the mess: duplicate keys, blank required cells, mixed date or currency formats.
2. Set a backup and version rule before any edit.
3. Define exact cleanup rules per column with examples of before and after.
4. Require a change log listing rows touched and rules applied.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user's inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
AGENT SPREADSHEET CLEANUP PLANNER RESULT
Mess inventory: <...>
Backup rule: <...>
Cleanup rules by column: <...>
Change log format: <...>
```

## Honesty rules

- Never delete rows silently; duplicates are flagged for a human decision first.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Sheet: 800 customer rows. Duplicates by email, dates in three formats, phone column must not change.

Output:

```
AGENT SPREADSHEET CLEANUP PLANNER RESULT
Mess inventory: Duplicate emails, three date formats, blank city cells
Backup rule: Save a dated copy before edits; cleanup happens on a working copy
Cleanup rules by column: Email lowercased and trimmed; dates to YYYY-MM-DD; phone column untouched
Change log format: Row, column, old value, new value, rule applied
```
