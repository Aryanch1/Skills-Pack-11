---
name: Agent Tool Schema Designer
description: "Designs tool schemas agents call correctly first time: names, descriptions, enums, and error shapes."
author: Aryanmouli Cherupalli
---

# Agent Tool Schema Designer

Author: Aryanmouli Cherupalli

Theme: Agent Infrastructure and MCP

Designs tool schemas agents call correctly first time: names, descriptions, enums, and error shapes.

## How to trigger this skill

**Command style**

- `/agent-tool-schema-designer`
- `/agent-tool-schema-designer` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Agent Tool Schema Designer for this"
- "Designs tool schemas agents call correctly first time: names, descriptions, enums, and error shapes."
- "Run /agent-tool-schema-designer on my details"

**Help style** - hear what this skill does without running it:

- `/agent-tool-schema-designer help`
- "What does /agent-tool-schema-designer do?"
- "Explain the Agent Tool Schema Designer skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. actions the agent must take
2. data each action needs
3. common call mistakes

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Name tools as verb plus object and describe when NOT to use each.
2. Constrain inputs with enums, ranges, and required versus optional fields.
3. Design error responses that tell the agent how to fix the call.
4. Write three example calls per tool, including one corrected failure.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user's inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
AGENT TOOL SCHEMA DESIGNER RESULT
Tool names and descriptions: <...>
Input constraints: <...>
Error response shape: <...>
Example calls: <...>
```

## Honesty rules

- A schema must never accept free text where a fixed choice exists.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Booking tools where agent confuses cancel and reschedule and invents date formats.

Output:

```
AGENT TOOL SCHEMA DESIGNER RESULT
Tool names and descriptions: cancel_booking and reschedule_booking each state when not to use the other
Input constraints: Dates as ISO format only, party size enum capped, booking id required
Error response shape: Error code, plain reason, and the exact field to fix
Example calls: One success, one boundary, one failure corrected using the error message
```
