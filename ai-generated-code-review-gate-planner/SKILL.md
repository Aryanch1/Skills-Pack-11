---
name: AI Generated Code Review Gate Planner
description: "Plans a review gate for AI generated code: diff size, tests, security scan, and human sign off rules."
author: Aryanmouli Cherupalli
---

# AI Generated Code Review Gate Planner

Author: Aryanmouli Cherupalli

Theme: Vibe Coding To Production

Plans a review gate for AI generated code: diff size, tests, security scan, and human sign off rules.

## How to trigger this skill

**Command style**

- `/ai-generated-code-review-gate-planner`
- `/ai-generated-code-review-gate-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use AI Generated Code Review Gate Planner for this"
- "Plans a review gate for AI generated code: diff size, tests, security scan, and human sign off rules."
- "Run /ai-generated-code-review-gate-planner on my details"

**Help style** - hear what this skill does without running it:

- `/ai-generated-code-review-gate-planner help`
- "What does /ai-generated-code-review-gate-planner do?"
- "Explain the AI Generated Code Review Gate Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. repo and team size
2. how code is generated
3. past incidents or fears

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Cap diff size per review and split generated changes by concern.
2. Require tests for changed behavior, written or verified by a human.
3. Run secret and dependency scans before human review starts.
4. Define sign off: who approves, and what blocks merge outright.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user's inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
AI GENERATED CODE REVIEW GATE PLANNER RESULT
Diff rules: <...>
Test requirements: <...>
Scan steps: <...>
Sign off and blockers: <...>
```

## Honesty rules

- Generated code gets more scrutiny than hand written code, never less.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Solo founder shipping AI written features daily, one past leaked key incident.

Output:

```
AI GENERATED CODE REVIEW GATE PLANNER RESULT
Diff rules: One feature per change, generated refactors reviewed separately
Test requirements: Every behavior change ships with a test that fails before the fix
Scan steps: Secret scan and dependency audit run before review, results attached
Sign off and blockers: Founder approves; any secret or failing test blocks merge
```
