---
name: Prompt To Context Migration Planner
description: "Migrates a fragile mega prompt into a context system: files, examples, and rules the agent loads on demand."
author: Aryanmouli Cherupalli
---

# Prompt To Context Migration Planner

Author: Aryanmouli Cherupalli

Theme: Agentic OS and Context Engineering

Migrates a fragile mega prompt into a context system: files, examples, and rules the agent loads on demand.

## How to trigger this skill

**Command style**

- `/prompt-to-context-migration-planner`
- `/prompt-to-context-migration-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Prompt To Context Migration Planner for this"
- "Migrates a fragile mega prompt into a context system: files, examples, and rules the agent loads on demand."
- "Run /prompt-to-context-migration-planner on my details"

**Help style** - hear what this skill does without running it:

- `/prompt-to-context-migration-planner help`
- "What does /prompt-to-context-migration-planner do?"
- "Explain the Prompt To Context Migration Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. the current mega prompt
2. tasks it serves
3. what breaks most often

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Split the prompt into identity, rules, knowledge, and examples.
2. Move knowledge into named files loaded only when relevant.
3. Keep a slim core prompt with pointers to each context file.
4. Test migration with three past tasks and compare outputs.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user's inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
PROMPT TO CONTEXT MIGRATION PLANNER RESULT
Prompt split: <...>
Context files: <...>
Slim core prompt: <...>
Migration test plan: <...>
```

## Honesty rules

- Never delete the old prompt until migrated version passes the comparison tests.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: 2000 word support prompt with policies, tone rules, and 30 examples pasted in, breaks on refunds.

Output:

```
PROMPT TO CONTEXT MIGRATION PLANNER RESULT
Prompt split: Identity and tone stay core, policies become files, examples become a library
Context files: refunds.md, shipping.md, tone-examples.md loaded by ticket type
Slim core prompt: Role, honesty rules, and file pointers in under 300 words
Migration test plan: Replay three past refund tickets, compare policy accuracy before switching
```
