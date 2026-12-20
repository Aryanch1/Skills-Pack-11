---
name: Agent Sandbox Policy Builder
description: "Builds a sandbox policy for agent code execution: filesystem, network, time, and output limits."
author: Aryanmouli Cherupalli
---

# Agent Sandbox Policy Builder

Author: Aryanmouli Cherupalli

Theme: Agent Infrastructure and MCP

Builds a sandbox policy for agent code execution: filesystem, network, time, and output limits.

## How to trigger this skill

**Command style**

- `/agent-sandbox-policy-builder`
- `/agent-sandbox-policy-builder` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Agent Sandbox Policy Builder for this"
- "Builds a sandbox policy for agent code execution: filesystem, network, time, and output limits."
- "Run /agent-sandbox-policy-builder on my details"

**Help style** - hear what this skill does without running it:

- `/agent-sandbox-policy-builder help`
- "What does /agent-sandbox-policy-builder do?"
- "Explain the Agent Sandbox Policy Builder skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. code the agent runs
2. data it may touch
3. network needs, if any

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Set filesystem rules: readable paths, writable scratch, everything else denied.
2. Set network rules: allowlist destinations or no network by default.
3. Cap runtime, memory, and output size with clear kill behavior.
4. Log every execution with inputs hash and result for later audit.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user's inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
AGENT SANDBOX POLICY BUILDER RESULT
Filesystem rules: <...>
Network rules: <...>
Resource caps: <...>
Execution logging: <...>
```

## Honesty rules

- Never run agent code with production credentials inside the sandbox.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Data analysis agent running Python on uploaded CSVs, no network needed, files up to 50 MB.

Output:

```
AGENT SANDBOX POLICY BUILDER RESULT
Filesystem rules: Read only the uploaded file, write only to scratch folder, no home access
Network rules: Network fully disabled; analysis needs no external calls
Resource caps: 60 seconds runtime, 1 GB memory, output capped and truncated with a note
Execution logging: Log code hash, file name, runtime, and success or error class
```
