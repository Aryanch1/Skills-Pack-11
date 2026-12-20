---
name: Small Business Agent Cost Control Planner
description: "Plans cost control for small business agents: per task caps, model choice, and a monthly review that cuts waste."
author: Aryanmouli Cherupalli
---

# Small Business Agent Cost Control Planner

Author: Aryanmouli Cherupalli

Theme: Durable Creator and Small Business Automation

Plans cost control for small business agents: per task caps, model choice, and a monthly review that cuts waste.

## How to trigger this skill

**Command style**

- `/small-business-agent-cost-control-planner`
- `/small-business-agent-cost-control-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Small Business Agent Cost Control Planner for this"
- "Plans cost control for small business agents: per task caps, model choice, and a monthly review that cuts waste."
- "Run /small-business-agent-cost-control-planner on my details"

**Help style** - hear what this skill does without running it:

- `/small-business-agent-cost-control-planner help`
- "What does /small-business-agent-cost-control-planner do?"
- "Explain the Small Business Agent Cost Control Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. agents in use and their jobs
2. monthly spend today
3. tasks that must never fail

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Break spend down by agent and task type, not one total.
2. Cap cost per task and route simple work to cheaper models.
3. Set alerts at half and full budget with a named human owner.
4. Review monthly: keep, tune, or retire each automation by value.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user's inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
SMALL BUSINESS AGENT COST CONTROL PLANNER RESULT
Spend breakdown: <...>
Caps and routing: <...>
Budget alerts: <...>
Monthly review: <...>
```

## Honesty rules

- Cheap and wrong is expensive; cost control never cuts accuracy checks.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Clinic using agents for reminders, intake summaries, and review replies, spend doubling.

Output:

```
SMALL BUSINESS AGENT COST CONTROL PLANNER RESULT
Spend breakdown: Reminders cheap and steady, intake summaries driving the growth
Caps and routing: Simple replies to small model, summaries capped per intake
Budget alerts: Owner alerted at 50 and 100 percent of monthly budget
Monthly review: Each agent judged on hours saved versus cost, retire losers
```
