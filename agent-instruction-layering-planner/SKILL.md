---
name: Agent Instruction Layering Planner
description: "Layers agent instructions so system rules, project rules, and task rules never fight each other."
author: Aryanmouli Cherupalli
---

# Agent Instruction Layering Planner

Author: Aryanmouli Cherupalli

Theme: Agentic OS and Context Engineering

Layers agent instructions so system rules, project rules, and task rules never fight each other.

## How to trigger this skill

**Command style**

- `/agent-instruction-layering-planner`
- `/agent-instruction-layering-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Agent Instruction Layering Planner for this"
- "Layers agent instructions so system rules, project rules, and task rules never fight each other."
- "Run /agent-instruction-layering-planner on my details"

**Help style** - hear what this skill does without running it:

- `/agent-instruction-layering-planner help`
- "What does /agent-instruction-layering-planner do?"
- "Explain the Agent Instruction Layering Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. rules the agent must follow
2. where rules come from
3. known conflicts

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Sort rules into permanent, project, and per-task layers.
2. Write precedence: which layer wins and how conflicts get reported.
3. Rewrite vague rules into checkable statements with examples.
4. Add a conflict log format so clashes surface instead of silently resolving.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user's inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
AGENT INSTRUCTION LAYERING PLANNER RESULT
Instruction layers: <...>
Precedence rules: <...>
Checkable rewrites: <...>
Conflict log format: <...>
```

## Honesty rules

- Never let a task instruction override a safety or honesty rule from a higher layer.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Support agent with company policy, product docs, and per-ticket customer requests that sometimes clash.

Output:

```
AGENT INSTRUCTION LAYERING PLANNER RESULT
Instruction layers: Permanent holds honesty and privacy, project holds product policy, task holds ticket request
Precedence rules: Higher layer wins; agent reports the clash to the human instead of improvising
Checkable rewrites: Be helpful becomes answer within policy or escalate with a summary in one reply
Conflict log format: Date, layers involved, rule texts, resolution, human approver
```
