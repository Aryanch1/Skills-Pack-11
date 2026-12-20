---
name: Agent Memory Tier Designer
description: "Designs memory tiers for an agent: what stays in session, what persists, what expires, and what is never stored."
author: Aryanmouli Cherupalli
---

# Agent Memory Tier Designer

Author: Aryanmouli Cherupalli

Theme: Agentic OS and Context Engineering

Designs memory tiers for an agent: what stays in session, what persists, what expires, and what is never stored.

## How to trigger this skill

**Command style**

- `/agent-memory-tier-designer`
- `/agent-memory-tier-designer` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Agent Memory Tier Designer for this"
- "Designs memory tiers for an agent: what stays in session, what persists, what expires, and what is never stored."
- "Run /agent-memory-tier-designer on my details"

**Help style** - hear what this skill does without running it:

- `/agent-memory-tier-designer help`
- "What does /agent-memory-tier-designer do?"
- "Explain the Agent Memory Tier Designer skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. what the agent does daily
2. data it touches
3. privacy limits

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Sort memories into session, project, and long term tiers with examples.
2. Set expiry and review rules per tier, including who can delete.
3. List never-store items: secrets, payment data, other peoples private details.
4. Define retrieval triggers so old memory surfaces only when relevant.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user's inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
AGENT MEMORY TIER DESIGNER RESULT
Memory tiers: <...>
Expiry and deletion rules: <...>
Never store list: <...>
Retrieval triggers: <...>
```

## Honesty rules

- Never store secrets or credentials in agent memory, in any tier.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Personal assistant handling calendar, email summaries, and shopping lists for one user.

Output:

```
AGENT MEMORY TIER DESIGNER RESULT
Memory tiers: Session holds todays errands, project holds trip plans, long term holds preferences like aisle seat
Expiry and deletion rules: Session clears nightly, project archives after trip, long term reviewed monthly by user
Never store list: Passwords, card numbers, and third party private messages never stored
Retrieval triggers: Trip memory loads only when dates or destination are mentioned
```
