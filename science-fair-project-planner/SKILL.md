---
name: Science Fair Project Planner
description: "Plans a science fair project end to end: testable question, fair experiment, data table, and a display board that tells the story."
author: Aryanmouli Cherupalli
---

# Science Fair Project Planner

Author: Aryanmouli Cherupalli

Theme: Everyday AI Helpers

Plans a science fair project end to end: testable question, fair experiment, data table, and a display board that tells the story.

## How to trigger this skill

**Command style**

- `/science-fair-project-planner`
- `/science-fair-project-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Science Fair Project Planner for this"
- "Plans a science fair project end to end: testable question, fair experiment, data table, and a display board that tells the story."
- "Run /science-fair-project-planner on my details"

**Help style** - hear what this skill does without running it:

- `/science-fair-project-planner help`
- "What does /science-fair-project-planner do?"
- "Explain the Science Fair Project Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. student age and interests
2. materials available at home
3. fair date and rules

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Turn an interest into a testable question with one variable.
2. Design a fair test: control, repeats, and what gets measured.
3. Build the data table before starting so recording is easy.
4. Outline the board: question, method, results chart, conclusion.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user's inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
SCIENCE FAIR PROJECT PLANNER RESULT
Testable question: <...>
Experiment design: <...>
Data table plan: <...>
Display board outline: <...>
```

## Honesty rules

- The student does the work and owns the conclusions; adults guide safety only.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Age 11, loves plants, has seeds, pots, sunny window, fair in five weeks.

Output:

```
SCIENCE FAIR PROJECT PLANNER RESULT
Testable question: Do bean seedlings grow taller with 6 or 10 hours of light daily?
Experiment design: Same seeds, soil, water; only light hours differ; five plants per group
Data table plan: Date, group, height per plant, average column
Display board outline: Question, hypothesis, method photos, growth chart, conclusion
```
