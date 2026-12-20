---
name: Vibe App Database Safety Planner
description: "Plans database safety for a fast built app: backups, migrations, constraints, and who can delete what."
author: Aryanmouli Cherupalli
---

# Vibe App Database Safety Planner

Author: Aryanmouli Cherupalli

Theme: Vibe Coding To Production

Plans database safety for a fast built app: backups, migrations, constraints, and who can delete what.

## How to trigger this skill

**Command style**

- `/vibe-app-database-safety-planner`
- `/vibe-app-database-safety-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Vibe App Database Safety Planner for this"
- "Plans database safety for a fast built app: backups, migrations, constraints, and who can delete what."
- "Run /vibe-app-database-safety-planner on my details"

**Help style** - hear what this skill does without running it:

- `/vibe-app-database-safety-planner help`
- "What does /vibe-app-database-safety-planner do?"
- "Explain the Vibe App Database Safety Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. database and hosting
2. data that must never be lost
3. who has access today

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Turn on automated backups and test one restore end to end.
2. Add constraints the app assumes: unique, not null, foreign keys.
3. Make migrations reversible and run them on a copy first.
4. Tighten access: app account least privilege, humans read only by default.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user's inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
VIBE APP DATABASE SAFETY PLANNER RESULT
Backup and restore test: <...>
Constraint list: <...>
Migration rules: <...>
Access tightening: <...>
```

## Honesty rules

- An untested backup is a hope, not a backup.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Marketplace prototype database with orders and seller payouts, one shared admin login.

Output:

```
VIBE APP DATABASE SAFETY PLANNER RESULT
Backup and restore test: Daily backups on, restore to a copy verified with order counts
Constraint list: Unique order id, payout amount positive, seller reference required
Migration rules: Every migration has a reverse step tested on the copy
Access tightening: App uses limited account, admin login removed from daily use
```
