---
name: Vibe App Deployment Rollback Planner
description: "Plans deployment and rollback for a vibe built app: versioned releases, health checks, and a one step way back."
author: Aryanmouli Cherupalli
---

# Vibe App Deployment Rollback Planner

Author: Aryanmouli Cherupalli

Theme: Vibe Coding To Production

Plans deployment and rollback for a vibe built app: versioned releases, health checks, and a one step way back.

## How to trigger this skill

**Command style**

- `/vibe-app-deployment-rollback-planner`
- `/vibe-app-deployment-rollback-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Vibe App Deployment Rollback Planner for this"
- "Plans deployment and rollback for a vibe built app: versioned releases, health checks, and a one step way back."
- "Run /vibe-app-deployment-rollback-planner on my details"

**Help style** - hear what this skill does without running it:

- `/vibe-app-deployment-rollback-planner help`
- "What does /vibe-app-deployment-rollback-planner do?"
- "Explain the Vibe App Deployment Rollback Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. hosting platform
2. release frequency
3. what a bad deploy costs

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Version every release so the previous good one is always named.
2. Add health checks that run before traffic switches.
3. Write rollback steps a tired human can follow at midnight.
4. Rehearse rollback once and record how long it took.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user's inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
VIBE APP DEPLOYMENT ROLLBACK PLANNER RESULT
Release versioning: <...>
Health checks: <...>
Rollback steps: <...>
Rehearsal record: <...>
```

## Honesty rules

- Never deploy on Friday night without a rehearsed rollback.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Creator storefront app deployed by pushing to main, last bad deploy took 3 hours to undo.

Output:

```
VIBE APP DEPLOYMENT ROLLBACK PLANNER RESULT
Release versioning: Tagged releases with changelog, previous tag always deployable
Health checks: Home page, checkout, and login checked before traffic switch
Rollback steps: One command redeploys previous tag, then verify checkout
Rehearsal record: Rollback practiced on staging, timed at 6 minutes
```
