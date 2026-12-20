---
name: Context Rot Detector
description: "Detects context rot in a long agent session: stale facts, contradicted instructions, and drifting goals."
author: Aryanmouli Cherupalli
---

# Context Rot Detector

Author: Aryanmouli Cherupalli

Theme: Agentic OS and Context Engineering

Detects context rot in a long agent session: stale facts, contradicted instructions, and drifting goals.

## How to trigger this skill

**Command style**

- `/context-rot-detector`
- `/context-rot-detector` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Context Rot Detector for this"
- "Detects context rot in a long agent session: stale facts, contradicted instructions, and drifting goals."
- "Run /context-rot-detector on my details"

**Help style** - hear what this skill does without running it:

- `/context-rot-detector help`
- "What does /context-rot-detector do?"
- "Explain the Context Rot Detector skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. session transcript or summary
2. original goal and constraints
3. known changes since start

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Extract every standing instruction and date it where possible.
2. Flag instructions contradicted by later messages or changed facts.
3. Check goal drift: compare recent actions against the original goal.
4. Recommend a refresh: what to restate, drop, or verify before continuing.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user's inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
CONTEXT ROT DETECTOR RESULT
Standing instructions: <...>
Stale or contradicted items: <...>
Goal drift check: <...>
Refresh plan: <...>
```

## Honesty rules

- Flag uncertainty instead of declaring rot where the transcript is ambiguous.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Coding session started as bug fix, later messages added a redesign, old file paths renamed midway.

Output:

```
CONTEXT ROT DETECTOR RESULT
Standing instructions: Fix checkout bug, keep API stable, no new dependencies
Stale or contradicted items: Old file path cart.ts renamed to basket.ts; no-new-dependencies contradicted by later chart request
Goal drift check: Recent work is redesign, original bug fix unverified
Refresh plan: Restate bug fix goal, update paths, verify fix, then decide redesign separately
```
