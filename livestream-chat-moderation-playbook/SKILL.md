---
name: Livestream Chat Moderation Playbook
description: "Writes a livestream chat moderation playbook: house rules, slow-mode triggers, timeout ladder, and mod shift notes."
author: Aryanmouli Cherupalli
---

# Livestream Chat Moderation Playbook

Author: Aryanmouli Cherupalli

Theme: AI Video and Creator Growth

Writes a livestream chat moderation playbook: house rules, slow-mode triggers, timeout ladder, and mod shift notes.

## How to trigger this skill

**Command style**

- `/livestream-chat-moderation-playbook`
- `/livestream-chat-moderation-playbook` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Livestream Chat Moderation Playbook for this"
- "Writes a livestream chat moderation playbook: house rules, slow-mode triggers, timeout ladder, and mod shift notes."
- "Run /livestream-chat-moderation-playbook on my details"

**Help style** - hear what this skill does without running it:

- `/livestream-chat-moderation-playbook help`
- "What does /livestream-chat-moderation-playbook do?"
- "Explain the Livestream Chat Moderation Playbook skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. stream topic and audience
2. chat size and platforms
3. topics or behaviors that are banned

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Write three to five house rules in friendly plain words.
2. Set triggers for slow mode, follower-only mode, and link blocking.
3. Build a timeout ladder: warn, short timeout, long timeout, ban, with examples.
4. Add a mod handover note format for long streams.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user's inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
LIVESTREAM CHAT MODERATION PLAYBOOK RESULT
House rules: <...>
Mode triggers: <...>
Timeout ladder: <...>
Mod handover format: <...>
```

## Honesty rules

- Moderation protects the room; it never targets viewers for disagreeing politely.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Gaming stream, 500 chatters, no spoilers, no self-promo links, family friendly language.

Output:

```
LIVESTREAM CHAT MODERATION PLAYBOOK RESULT
House rules: Be kind, no spoilers, no promo links, keep language family friendly
Mode triggers: Slow mode at raid spikes; follower-only if spam wave hits; links blocked by default
Timeout ladder: Friendly warning, 5 minute timeout, 1 hour timeout, ban for repeat abuse
Mod handover format: Current mode, watchlist names, open issues, stream time marker
```
