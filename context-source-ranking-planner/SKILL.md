---
name: Context Source Ranking Planner
description: "Ranks context sources for an agent so trusted, fresh sources beat stale or noisy ones."
author: Aryanmouli Cherupalli
---

# Context Source Ranking Planner

Author: Aryanmouli Cherupalli

Theme: Agentic OS and Context Engineering

Ranks context sources for an agent so trusted, fresh sources beat stale or noisy ones.

## How to trigger this skill

**Command style**

- `/context-source-ranking-planner`
- `/context-source-ranking-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Context Source Ranking Planner for this"
- "Ranks context sources for an agent so trusted, fresh sources beat stale or noisy ones."
- "Run /context-source-ranking-planner on my details"

**Help style** - hear what this skill does without running it:

- `/context-source-ranking-planner help`
- "What does /context-source-ranking-planner do?"
- "Explain the Context Source Ranking Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. sources the agent can read
2. how often each changes
3. cost of a wrong answer

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Score each source on trust, freshness, and coverage for the task.
2. Set reading order and when a lower source may override a higher one.
3. Define staleness checks: timestamps, version markers, owner confirmation.
4. Plan fallback when the top source is missing or contradicts itself.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user's inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
CONTEXT SOURCE RANKING PLANNER RESULT
Source ranking: <...>
Reading order: <...>
Staleness checks: <...>
Fallback plan: <...>
```

## Honesty rules

- Never rank a source high on trust without evidence the user provided.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Pricing agent reading a price sheet updated weekly, old PDFs, and chat messages from sales.

Output:

```
CONTEXT SOURCE RANKING PLANNER RESULT
Source ranking: Price sheet first, sales chat second for exceptions, old PDFs last and flagged
Reading order: Check sheet, then recent chat for overrides, PDFs only for history
Staleness checks: Sheet must show this weeks date; undated copies treated as stale
Fallback plan: If sheet missing, quote no price and ask owner instead of using PDF
```
