---
name: Wedding Guest Logistics Planner
description: "Plans wedding guest logistics: travel and hotel info, RSVP tracking, seating inputs, and day-of communication."
author: Aryanmouli Cherupalli
---

# Wedding Guest Logistics Planner

Author: Aryanmouli Cherupalli

Theme: Everyday AI Helpers

Plans wedding guest logistics: travel and hotel info, RSVP tracking, seating inputs, and day-of communication.

## How to trigger this skill

**Command style**

- `/wedding-guest-logistics-planner`
- `/wedding-guest-logistics-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Wedding Guest Logistics Planner for this"
- "Plans wedding guest logistics: travel and hotel info, RSVP tracking, seating inputs, and day-of communication."
- "Run /wedding-guest-logistics-planner on my details"

**Help style** - hear what this skill does without running it:

- `/wedding-guest-logistics-planner help`
- "What does /wedding-guest-logistics-planner do?"
- "Explain the Wedding Guest Logistics Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. venue, date, and guest count
2. out-of-town guest share
3. events across the weekend

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Write the guest info pack: venue, timing, dress code, parking.
2. Track RSVPs with meal choices and plus-ones in one table.
3. Collect seating inputs: groups to keep together, sensitivities.
4. Plan day-of messages: reminders, delays, photo sharing.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user's inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
WEDDING GUEST LOGISTICS PLANNER RESULT
Guest info pack: <...>
RSVP tracker fields: <...>
Seating inputs: <...>
Day-of communication plan: <...>
```

## Honesty rules

- Guest data stays private; share only what each guest needs for the day.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Venue garden hall, 120 guests, half traveling, ceremony plus reception same day.

Output:

```
WEDDING GUEST LOGISTICS PLANNER RESULT
Guest info pack: Address, ceremony time, dress code, parking and hotel block details
RSVP tracker fields: Name, attending, meal choice, plus-one, travel needs
Seating inputs: Family tables, college friends together, keep two relatives apart
Day-of communication plan: Morning reminder text, one contact for questions, photo link after
```
