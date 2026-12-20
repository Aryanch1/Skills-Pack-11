---
name: Context Handoff Packet Builder
description: "Builds a handoff packet so a fresh agent session continues work without re-asking settled questions."
author: Aryanmouli Cherupalli
---

# Context Handoff Packet Builder

Author: Aryanmouli Cherupalli

Theme: Agentic OS and Context Engineering

Builds a handoff packet so a fresh agent session continues work without re-asking settled questions.

## How to trigger this skill

**Command style**

- `/context-handoff-packet-builder`
- `/context-handoff-packet-builder` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Context Handoff Packet Builder for this"
- "Builds a handoff packet so a fresh agent session continues work without re-asking settled questions."
- "Run /context-handoff-packet-builder on my details"

**Help style** - hear what this skill does without running it:

- `/context-handoff-packet-builder help`
- "What does /context-handoff-packet-builder do?"
- "Explain the Context Handoff Packet Builder skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. current state of the work
2. decisions already made
3. open questions and next step

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Summarize state in present tense: done, in progress, blocked.
2. Record each decision with its reason in one line so it is not reopened.
3. Separate open questions from assumptions, naming who must answer each.
4. End with the exact next action and the file or link it starts from.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user's inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
CONTEXT HANDOFF PACKET BUILDER RESULT
State summary: <...>
Decisions with reasons: <...>
Open questions: <...>
Exact next action: <...>
```

## Honesty rules

- Never present an assumption as a decision; label guesses plainly.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Half-built invoice app, chose Postgres for reporting, payment provider undecided, next is schema draft.

Output:

```
CONTEXT HANDOFF PACKET BUILDER RESULT
State summary: Invoice app half built, auth done, billing blocked on provider choice
Decisions with reasons: Postgres chosen because monthly reporting needs joins
Open questions: Payment provider choice needs owner answer; tax rate source assumed, not decided
Exact next action: Draft invoice schema in db/schema.sql starting from customers table
```
