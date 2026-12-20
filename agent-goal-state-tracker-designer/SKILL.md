---
name: Agent Goal State Tracker Designer
description: "Designs a goal state tracker so a long running agent always knows progress, blockers, and done criteria."
author: Aryanmouli Cherupalli
---

# Agent Goal State Tracker Designer

Author: Aryanmouli Cherupalli

Theme: Agentic OS and Context Engineering

Designs a goal state tracker so a long running agent always knows progress, blockers, and done criteria.

## How to trigger this skill

**Command style**

- `/agent-goal-state-tracker-designer`
- `/agent-goal-state-tracker-designer` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Agent Goal State Tracker Designer for this"
- "Designs a goal state tracker so a long running agent always knows progress, blockers, and done criteria."
- "Run /agent-goal-state-tracker-designer on my details"

**Help style** - hear what this skill does without running it:

- `/agent-goal-state-tracker-designer help`
- "What does /agent-goal-state-tracker-designer do?"
- "Explain the Agent Goal State Tracker Designer skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. the long running goal
2. milestones and dependencies
3. who reviews progress

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Break the goal into milestones each with a visible done signal.
2. Define state fields: status, evidence, blocker, owner, last update.
3. Set update rhythm and what counts as evidence versus a claim.
4. Add stall rules: when silence or no progress triggers escalation.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user's inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
AGENT GOAL STATE TRACKER DESIGNER RESULT
Milestones and done signals: <...>
State fields: <...>
Update and evidence rules: <...>
Stall escalation: <...>
```

## Honesty rules

- Progress claims need evidence; never mark a milestone done on intention.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Agent migrating 200 product listings over two weeks, owner reviews twice a week.

Output:

```
AGENT GOAL STATE TRACKER DESIGNER RESULT
Milestones and done signals: Listings exported, cleaned, imported, spot checked; done signal is counts matching
State fields: Milestone, status, evidence link, blocker, owner, updated date
Update and evidence rules: Update daily with counts; evidence is export file or screenshot, not a claim
Stall escalation: No count change for two days escalates to owner with blocker summary
```
