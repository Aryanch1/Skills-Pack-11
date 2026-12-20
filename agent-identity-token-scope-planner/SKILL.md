---
name: Agent Identity Token Scope Planner
description: "Plans identity and token scopes so each agent acts as itself, with short lived, narrow, revocable access."
author: Aryanmouli Cherupalli
---

# Agent Identity Token Scope Planner

Author: Aryanmouli Cherupalli

Theme: Agent Infrastructure and MCP

Plans identity and token scopes so each agent acts as itself, with short lived, narrow, revocable access.

## How to trigger this skill

**Command style**

- `/agent-identity-token-scope-planner`
- `/agent-identity-token-scope-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Agent Identity Token Scope Planner for this"
- "Plans identity and token scopes so each agent acts as itself, with short lived, narrow, revocable access."
- "Run /agent-identity-token-scope-planner on my details"

**Help style** - hear what this skill does without running it:

- `/agent-identity-token-scope-planner help`
- "What does /agent-identity-token-scope-planner do?"
- "Explain the Agent Identity Token Scope Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. agents and services they access
2. actions each agent needs
3. revocation needs

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Give each agent its own identity, never a shared human account.
2. Scope tokens per service and action with short expiry and refresh rules.
3. Plan revocation: one switch per agent plus a global kill switch.
4. Audit trail: every action attributable to agent, task, and approver.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user's inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
AGENT IDENTITY TOKEN SCOPE PLANNER RESULT
Agent identities: <...>
Token scopes and expiry: <...>
Revocation plan: <...>
Audit trail design: <...>
```

## Honesty rules

- Never share a humans personal token with an agent, even temporarily.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Three agents touching email, drive, and a CRM; today all share one admin login.

Output:

```
AGENT IDENTITY TOKEN SCOPE PLANNER RESULT
Agent identities: Separate identity per agent named by role, no shared admin login
Token scopes and expiry: Email agent read and draft only, tokens expire hourly
Revocation plan: Per agent revoke plus global kill switch tested monthly
Audit trail design: Log agent, task id, action, target, and approver for gated actions
```
