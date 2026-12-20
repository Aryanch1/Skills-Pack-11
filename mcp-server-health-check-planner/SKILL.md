---
name: MCP Server Health Check Planner
description: "Plans health checks for MCP servers: liveness, tool list drift, latency, and a safe degraded mode."
author: Aryanmouli Cherupalli
---

# MCP Server Health Check Planner

Author: Aryanmouli Cherupalli

Theme: Agent Infrastructure and MCP

Plans health checks for MCP servers: liveness, tool list drift, latency, and a safe degraded mode.

## How to trigger this skill

**Command style**

- `/mcp-server-health-check-planner`
- `/mcp-server-health-check-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use MCP Server Health Check Planner for this"
- "Plans health checks for MCP servers: liveness, tool list drift, latency, and a safe degraded mode."
- "Run /mcp-server-health-check-planner on my details"

**Help style** - hear what this skill does without running it:

- `/mcp-server-health-check-planner help`
- "What does /mcp-server-health-check-planner do?"
- "Explain the MCP Server Health Check Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. servers in use and their tools
2. uptime needs
3. what breaks when a server dies

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Define liveness and readiness checks with intervals and timeouts.
2. Detect tool list drift: new, removed, or renamed tools alert a human.
3. Track latency per tool and flag slow tools before users feel it.
4. Write degraded mode: which tasks pause, which continue, what users are told.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user's inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
MCP SERVER HEALTH CHECK PLANNER RESULT
Health checks: <...>
Drift detection: <...>
Latency tracking: <...>
Degraded mode plan: <...>
```

## Honesty rules

- A health check must never mutate data to prove the server works.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Three MCP servers for files, calendar, and CRM; calendar outage blocks scheduling agent.

Output:

```
MCP SERVER HEALTH CHECK PLANNER RESULT
Health checks: Ping every minute, tool list fetch every 15 minutes, timeout 5 seconds
Drift detection: Daily diff of tool names and schemas, changes alert owner before use
Latency tracking: Per tool median latency logged, alert above 3 seconds sustained
Degraded mode plan: Scheduling pauses with honest message, file and CRM tasks continue
```
