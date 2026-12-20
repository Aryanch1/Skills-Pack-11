---
name: Prototype To Production Migration Planner
description: "Plans migrating a prototype to production: data move, environment split, domain, and rollback rehearsal."
author: Aryanmouli Cherupalli
---

# Prototype To Production Migration Planner

Author: Aryanmouli Cherupalli

Theme: Vibe Coding To Production

Plans migrating a prototype to production: data move, environment split, domain, and rollback rehearsal.

## How to trigger this skill

**Command style**

- `/prototype-to-production-migration-planner`
- `/prototype-to-production-migration-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Prototype To Production Migration Planner for this"
- "Plans migrating a prototype to production: data move, environment split, domain, and rollback rehearsal."
- "Run /prototype-to-production-migration-planner on my details"

**Help style** - hear what this skill does without running it:

- `/prototype-to-production-migration-planner help`
- "What does /prototype-to-production-migration-planner do?"
- "Explain the Prototype To Production Migration Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. prototype location and data
2. production target
3. downtime tolerance

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Map what moves: code, data, files, scheduled jobs, secrets.
2. Split environments so testing never touches production data.
3. Rehearse rollback before cutover, with a named decision maker.
4. Write the cutover runbook hour by hour with checks.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user's inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
PROTOTYPE TO PRODUCTION MIGRATION PLANNER RESULT
Migration map: <...>
Environment split: <...>
Rollback rehearsal: <...>
Cutover runbook: <...>
```

## Honesty rules

- Never migrate without a tested way back to the working prototype.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Prototype on a laptop with 500 user records, moving to cloud hosting, weekend cutover.

Output:

```
PROTOTYPE TO PRODUCTION MIGRATION PLANNER RESULT
Migration map: Code repo, database export, uploaded files, two cron jobs, secrets list
Environment split: Staging mirrors production shape with fake data only
Rollback rehearsal: Restore laptop version once and time it before cutover day
Cutover runbook: Freeze writes, export, import, verify counts, switch domain, monitor
```
