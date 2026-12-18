---
name: Agent File Inbox Organizer Rules
description: "Writes filing rules for an agent that organizes a downloads or inbox folder: naming, folders, duplicates, and what stays untouched."
author: Aryanmouli Cherupalli
---

# Agent File Inbox Organizer Rules

Author: Aryanmouli Cherupalli

Theme: Agent Workflows in the Wild

Writes filing rules for an agent that organizes a downloads or inbox folder: naming, folders, duplicates, and what stays untouched.

## How to trigger this skill

**Command style**

- `/agent-file-inbox-organizer-rules`
- `/agent-file-inbox-organizer-rules` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Agent File Inbox Organizer Rules for this"
- "Writes filing rules for an agent that organizes a downloads or inbox folder: naming, folders, duplicates, and what stays untouched."
- "Run /agent-file-inbox-organizer-rules on my details"

**Help style** - hear what this skill does without running it:

- `/agent-file-inbox-organizer-rules help`
- "What does /agent-file-inbox-organizer-rules do?"
- "Explain the Agent File Inbox Organizer Rules skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. folder contents in general
2. folder structure you want
3. file types that must never move

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Define naming pattern: date, topic, version, with examples.
2. Map file types and senders to destination folders.
3. Set duplicate handling: keep newest, quarantine older copies for review.
4. List protected zones the agent never touches, like signed contracts.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user's inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
AGENT FILE INBOX ORGANIZER RULES RESULT
Naming pattern with examples: <...>
Folder map: <...>
Duplicate handling: <...>
Protected zones: <...>
```

## Honesty rules

- Organizing never means deleting; anything unsure goes to a review folder.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Downloads folder full of invoices, screenshots, installers. Want Finance, Media, Software folders. Signed contracts untouched.

Output:

```
AGENT FILE INBOX ORGANIZER RULES RESULT
Naming pattern with examples: 2026-12-18_invoice_vendor.pdf, 2026-12-18_screenshot_dashboard.png
Folder map: Invoices to Finance, images to Media, installers to Software
Duplicate handling: Keep newest in place, move older copies to Review/Duplicates
Protected zones: Signed contracts folder is never opened or moved
```
