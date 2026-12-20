---
name: Agent Cost Per Task Meter Planner
description: "Plans cost metering per agent task: tokens, tool calls, retries, and a budget stop that actually stops."
author: Aryanmouli Cherupalli
---

# Agent Cost Per Task Meter Planner

Author: Aryanmouli Cherupalli

Theme: Agent Infrastructure and MCP

Plans cost metering per agent task: tokens, tool calls, retries, and a budget stop that actually stops.

## How to trigger this skill

**Command style**

- `/agent-cost-per-task-meter-planner`
- `/agent-cost-per-task-meter-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Agent Cost Per Task Meter Planner for this"
- "Plans cost metering per agent task: tokens, tool calls, retries, and a budget stop that actually stops."
- "Run /agent-cost-per-task-meter-planner on my details"

**Help style** - hear what this skill does without running it:

- `/agent-cost-per-task-meter-planner help`
- "What does /agent-cost-per-task-meter-planner do?"
- "Explain the Agent Cost Per Task Meter Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. agent tasks and their value
2. model and tool pricing known
3. monthly budget limit

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Define the cost unit: per task completed, not per message sent.
2. Instrument tokens, tool calls, and retries as separate line items.
3. Set soft alert and hard stop thresholds per task and per day.
4. Report cost beside outcome so cheap failures are visible.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user's inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
AGENT COST PER TASK METER PLANNER RESULT
Cost unit definition: <...>
Metering line items: <...>
Alert and stop thresholds: <...>
Cost outcome report: <...>
```

## Honesty rules

- Show arithmetic with user given prices only; never invent vendor pricing.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Support agent handling 1000 tickets monthly, budget 300 dollars, retries unknown today.

Output:

```
AGENT COST PER TASK METER PLANNER RESULT
Cost unit definition: Cost per resolved ticket, unresolved tickets reported separately
Metering line items: Input tokens, output tokens, tool calls, retries per ticket
Alert and stop thresholds: Alert at 70 percent of 300 dollar budget, hard stop at 100 percent
Cost outcome report: Weekly table of resolved count, total cost, cost per resolution
```
