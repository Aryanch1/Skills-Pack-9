---
name: Caption Timing Readability Checker
description: "Checks video captions for timing and readability: line length, reading speed, speaker changes, and sound-off comprehension."
author: Aryanmouli Cherupalli
---

# Caption Timing Readability Checker

Author: Aryanmouli Cherupalli

Theme: AI Video and Creator Growth

Checks video captions for timing and readability: line length, reading speed, speaker changes, and sound-off comprehension.

## How to trigger this skill

**Command style**

- `/caption-timing-readability-checker`
- `/caption-timing-readability-checker` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Caption Timing Readability Checker for this"
- "Checks video captions for timing and readability: line length, reading speed, speaker changes, and sound-off comprehension."
- "Run /caption-timing-readability-checker on my details"

**Help style** - hear what this skill does without running it:

- `/caption-timing-readability-checker help`
- "What does /caption-timing-readability-checker do?"
- "Explain the Caption Timing Readability Checker skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. caption text or transcript with timings
2. video length and platform
3. audience reading needs

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Measure characters per second per caption and flag lines too fast to read.
2. Split long lines at natural phrase breaks, two lines maximum.
3. Mark speaker changes and important sounds for deaf viewers.
4. Test sound-off comprehension: captions alone should carry the story.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user's inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
CAPTION TIMING READABILITY CHECKER RESULT
Reading speed flags: <...>
Line split fixes: <...>
Speaker and sound cues: <...>
Sound-off verdict: <...>
```

## Honesty rules

- Captions are access, not decoration; accuracy beats style every time.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: 60 second reel, captions average 28 characters per second, two speakers, music bed.

Output:

```
CAPTION TIMING READABILITY CHECKER RESULT
Reading speed flags: Three captions above 20 characters per second need splitting
Line split fixes: Break at commas, keep phrases whole, max two lines
Speaker and sound cues: Label speaker two, note doorbell sound at 0:32
Sound-off verdict: Story clear muted after fixes; one joke needs a visual cue
```
