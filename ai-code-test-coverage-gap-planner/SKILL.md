---
name: AI Code Test Coverage Gap Planner
description: "Finds test gaps in AI written code: untested branches, money paths, and edge cases that demos never hit."
author: Aryanmouli Cherupalli
---

# AI Code Test Coverage Gap Planner

Author: Aryanmouli Cherupalli

Theme: Vibe Coding To Production

Finds test gaps in AI written code: untested branches, money paths, and edge cases that demos never hit.

## How to trigger this skill

**Command style**

- `/ai-code-test-coverage-gap-planner`
- `/ai-code-test-coverage-gap-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use AI Code Test Coverage Gap Planner for this"
- "Finds test gaps in AI written code: untested branches, money paths, and edge cases that demos never hit."
- "Run /ai-code-test-coverage-gap-planner on my details"

**Help style** - hear what this skill does without running it:

- `/ai-code-test-coverage-gap-planner help`
- "What does /ai-code-test-coverage-gap-planner do?"
- "Explain the AI Code Test Coverage Gap Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. codebase or feature list
2. existing tests
3. riskiest user flows

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. List user flows by money, data loss, and security risk first.
2. Map existing tests to flows and mark uncovered branches.
3. Write edge cases per gap: empty, duplicate, concurrent, expired.
4. Order new tests by risk reduced per hour of writing.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user's inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
AI CODE TEST COVERAGE GAP PLANNER RESULT
Risk ranked flows: <...>
Coverage map: <...>
Edge cases: <...>
Test order: <...>
```

## Honesty rules

- Coverage percentage alone proves nothing; untested money paths are the metric.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: AI built invoicing app, happy path tests exist, refunds and duplicates untested.

Output:

```
AI CODE TEST COVERAGE GAP PLANNER RESULT
Risk ranked flows: Charging, refunds, invoice totals, then cosmetic flows
Coverage map: Charging covered, refunds and duplicate submissions uncovered
Edge cases: Double click pay, expired card, refund after partial payment, zero amount
Test order: Duplicate payment first, refund paths second, totals rounding third
```
