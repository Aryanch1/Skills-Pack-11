---
name: Session Compaction Playbook Builder
description: "Builds a compaction playbook: when to summarize a long session and what the summary must preserve."
author: Aryanmouli Cherupalli
---

# Session Compaction Playbook Builder

Author: Aryanmouli Cherupalli

Theme: Agentic OS and Context Engineering

Builds a compaction playbook: when to summarize a long session and what the summary must preserve.

## How to trigger this skill

**Command style**

- `/session-compaction-playbook-builder`
- `/session-compaction-playbook-builder` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Session Compaction Playbook Builder for this"
- "Builds a compaction playbook: when to summarize a long session and what the summary must preserve."
- "Run /session-compaction-playbook-builder on my details"

**Help style** - hear what this skill does without running it:

- `/session-compaction-playbook-builder help`
- "What does /session-compaction-playbook-builder do?"
- "Explain the Session Compaction Playbook Builder skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. typical session length and work type
2. what gets lost in summaries today
3. tools or files the agent uses

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Set compaction triggers by length, topic switch, or milestone.
2. List must-preserve items: decisions, identifiers, open loops, exact numbers.
3. Write the summary template with fixed headings in fixed order.
4. Add a verification step: three questions the compacted session must answer.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user's inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
SESSION COMPACTION PLAYBOOK BUILDER RESULT
Compaction triggers: <...>
Must preserve list: <...>
Summary template: <...>
Verification questions: <...>
```

## Honesty rules

- Never compact away exact numbers, names, or commitments into vague wording.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Research sessions running 3 hours, summaries keep losing source names and exact figures.

Output:

```
SESSION COMPACTION PLAYBOOK BUILDER RESULT
Compaction triggers: Compact at topic switch, every 90 minutes, and before any decision checkpoint
Must preserve list: Source names, exact figures with units, decisions, open questions, file paths
Summary template: Goal, Findings with sources, Decisions, Open loops, Next step
Verification questions: What was decided, which source said the key figure, what is still open
```
