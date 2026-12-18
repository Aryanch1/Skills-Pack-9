---
name: AI Answer Sentiment Tracker
description: "Tracks how AI answers describe your brand over time: tone, claims, competitors named, and shifts worth acting on."
author: Aryanmouli Cherupalli
---

# AI Answer Sentiment Tracker

Author: Aryanmouli Cherupalli

Theme: AI Search and GEO Visibility

Tracks how AI answers describe your brand over time: tone, claims, competitors named, and shifts worth acting on.

## How to trigger this skill

**Command style**

- `/ai-answer-sentiment-tracker`
- `/ai-answer-sentiment-tracker` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use AI Answer Sentiment Tracker for this"
- "Tracks how AI answers describe your brand over time: tone, claims, competitors named, and shifts worth acting on."
- "Run /ai-answer-sentiment-tracker on my details"

**Help style** - hear what this skill does without running it:

- `/ai-answer-sentiment-tracker help`
- "What does /ai-answer-sentiment-tracker do?"
- "Explain the AI Answer Sentiment Tracker skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. brand and category
2. prompts to test each week
3. competitors to watch

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Fix a prompt panel and run it on the same schedule each week.
2. Log tone, factual claims, and which competitors get recommended.
3. Flag sentiment shifts and new wrong claims with dates.
4. Turn findings into one content or PR action per week.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user's inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
AI ANSWER SENTIMENT TRACKER RESULT
Prompt panel: <...>
Weekly log format: <...>
Shift alerts: <...>
Weekly action rule: <...>
```

## Honesty rules

- Sentiment tracking observes answers; it never fabricates screenshots or scores.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Brand: a budgeting app. Prompts: best budgeting apps, is the app safe, app versus rival.

Output:

```
AI ANSWER SENTIMENT TRACKER RESULT
Prompt panel: Best budgeting apps 2026, Is the app safe with bank data, App versus main rival
Weekly log format: Date, prompt, tone, claims made, competitors named, link or screenshot note
Shift alerts: New negative claim or rival replacing you in recommendations
Weekly action rule: Publish or update one asset answering the week's weakest prompt
```
