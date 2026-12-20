---
name: MCP Tool Permission Scoper
description: "Scopes MCP tool permissions per agent: read versus write, per resource, with approval gates for risky actions."
author: Aryanmouli Cherupalli
---

# MCP Tool Permission Scoper

Author: Aryanmouli Cherupalli

Theme: Agent Infrastructure and MCP

Scopes MCP tool permissions per agent: read versus write, per resource, with approval gates for risky actions.

## How to trigger this skill

**Command style**

- `/mcp-tool-permission-scoper`
- `/mcp-tool-permission-scoper` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use MCP Tool Permission Scoper for this"
- "Scopes MCP tool permissions per agent: read versus write, per resource, with approval gates for risky actions."
- "Run /mcp-tool-permission-scoper on my details"

**Help style** - hear what this skill does without running it:

- `/mcp-tool-permission-scoper help`
- "What does /mcp-tool-permission-scoper do?"
- "Explain the MCP Tool Permission Scoper skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. tools the server exposes
2. who or what calls them
3. actions that must never auto-run

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Classify each tool read, write, or destructive with examples.
2. Scope access per resource: folders, tables, accounts, environments.
3. Place approval gates before destructive or external facing actions.
4. Write the permission table an operator can audit in one page.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user's inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
MCP TOOL PERMISSION SCOPER RESULT
Tool classification: <...>
Resource scopes: <...>
Approval gates: <...>
Permission table: <...>
```

## Honesty rules

- Default to least privilege; a tool not listed is denied, not allowed.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: MCP server with file read, file write, email send, and database delete tools for a research agent.

Output:

```
MCP TOOL PERMISSION SCOPER RESULT
Tool classification: File read is read, file write is write, email send is external, database delete is destructive
Resource scopes: Reads limited to research folder, writes to drafts folder only
Approval gates: Email send and any delete need human approval every time
Permission table: One page listing tool, class, scope, gate, and owner
```
