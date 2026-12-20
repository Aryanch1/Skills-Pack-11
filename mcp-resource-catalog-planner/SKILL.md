---
name: MCP Resource Catalog Planner
description: "Plans an MCP resource catalog: what agents can read, how it is described, and how stale entries are pruned."
author: Aryanmouli Cherupalli
---

# MCP Resource Catalog Planner

Author: Aryanmouli Cherupalli

Theme: Agent Infrastructure and MCP

Plans an MCP resource catalog: what agents can read, how it is described, and how stale entries are pruned.

## How to trigger this skill

**Command style**

- `/mcp-resource-catalog-planner`
- `/mcp-resource-catalog-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use MCP Resource Catalog Planner for this"
- "Plans an MCP resource catalog: what agents can read, how it is described, and how stale entries are pruned."
- "Run /mcp-resource-catalog-planner on my details"

**Help style** - hear what this skill does without running it:

- `/mcp-resource-catalog-planner help`
- "What does /mcp-resource-catalog-planner do?"
- "Explain the MCP Resource Catalog Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. resources agents should read
2. owners of each resource
3. how often content changes

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Catalog each resource with purpose, owner, and update rhythm.
2. Write descriptions that tell agents when to read each resource.
3. Set access levels so sensitive resources need explicit grants.
4. Prune stale entries on a schedule with owner confirmation.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user's inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
MCP RESOURCE CATALOG PLANNER RESULT
Catalog entries: <...>
Description standards: <...>
Access levels: <...>
Pruning schedule: <...>
```

## Honesty rules

- A catalog entry without an owner is removed, not left to rot.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Team MCP server exposing docs, schemas, and dashboards; half the entries ownerless.

Output:

```
MCP RESOURCE CATALOG PLANNER RESULT
Catalog entries: Each resource lists purpose, owner, format, and update rhythm
Description standards: Description states question it answers and when not to use it
Access levels: Public internal by default, customer data resources grant only
Pruning schedule: Quarterly owner confirmation, unconfirmed entries removed
```
