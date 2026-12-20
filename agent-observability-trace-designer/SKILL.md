---
name: Agent Observability Trace Designer
description: "Designs agent traces humans can debug: steps, tool calls, decisions, and cost in one readable timeline."
author: Aryanmouli Cherupalli
---

# Agent Observability Trace Designer

Author: Aryanmouli Cherupalli

Theme: Agent Infrastructure and MCP

Designs agent traces humans can debug: steps, tool calls, decisions, and cost in one readable timeline.

## How to trigger this skill

**Command style**

- `/agent-observability-trace-designer`
- `/agent-observability-trace-designer` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Agent Observability Trace Designer for this"
- "Designs agent traces humans can debug: steps, tool calls, decisions, and cost in one readable timeline."
- "Run /agent-observability-trace-designer on my details"

**Help style** - hear what this skill does without running it:

- `/agent-observability-trace-designer help`
- "What does /agent-observability-trace-designer do?"
- "Explain the Agent Observability Trace Designer skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. agent workflow steps
2. failures that are hard to debug
3. who reads traces

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Define trace events: goal, plan, tool call, result, decision, outcome.
2. Attach cost and latency to each step, totals at the end.
3. Redact secrets and personal data from traces by design.
4. Add a one screen summary view before the full timeline.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user's inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
AGENT OBSERVABILITY TRACE DESIGNER RESULT
Trace events: <...>
Cost and latency fields: <...>
Redaction rules: <...>
Summary view: <...>
```

## Honesty rules

- Traces must never become a backdoor copy of secrets or private data.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Research agent whose wrong answers take hours to debug because steps are invisible.

Output:

```
AGENT OBSERVABILITY TRACE DESIGNER RESULT
Trace events: Goal, sources chosen, searches run, pages read, claims drafted, final answer
Cost and latency fields: Tokens and seconds per step with run totals
Redaction rules: Keys, emails, and personal data masked before storage
Summary view: Outcome, sources used, total cost, and first suspicious step highlighted
```
