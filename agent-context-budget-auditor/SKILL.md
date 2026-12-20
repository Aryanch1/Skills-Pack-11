---
name: Agent Context Budget Auditor
description: "Audits where an agents context budget actually goes and cuts the biggest waste first."
author: Aryanmouli Cherupalli
---

# Agent Context Budget Auditor

Author: Aryanmouli Cherupalli

Theme: Agentic OS and Context Engineering

Audits where an agents context budget actually goes and cuts the biggest waste first.

## How to trigger this skill

**Command style**

- `/agent-context-budget-auditor`
- `/agent-context-budget-auditor` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Agent Context Budget Auditor for this"
- "Audits where an agents context budget actually goes and cuts the biggest waste first."
- "Run /agent-context-budget-auditor on my details"

**Help style** - hear what this skill does without running it:

- `/agent-context-budget-auditor help`
- "What does /agent-context-budget-auditor do?"
- "Explain the Agent Context Budget Auditor skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. sample sessions or token reports
2. context sections in use
3. quality complaints

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Break token use down by section: system, history, tools, sources.
2. Find repeated or dead content loaded every turn without effect.
3. Rank cuts by tokens saved versus risk to answer quality.
4. Set a budget per section with an alert when one section balloons.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user's inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
AGENT CONTEXT BUDGET AUDITOR RESULT
Token breakdown: <...>
Waste found: <...>
Ranked cuts: <...>
Section budgets: <...>
```

## Honesty rules

- Measure before cutting; never shrink context blindly and call it efficiency.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Agent using 80k tokens per task, half is tool schemas, history repeats full file contents.

Output:

```
AGENT CONTEXT BUDGET AUDITOR RESULT
Token breakdown: Tool schemas 40k, history 25k, sources 10k, system 5k of 80k total
Waste found: Full files re-pasted each turn; unused tool schemas loaded always
Ranked cuts: Load tools on demand saves most, then summarize history, then trim sources
Section budgets: Tools capped 10k, history 15k, alert if any section doubles
```
