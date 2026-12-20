---
name: Context Pack Assembler
description: "Assembles a lean context pack for an agent task: goal, constraints, source excerpts, examples, and what to leave out."
author: Aryanmouli Cherupalli
---

# Context Pack Assembler

Author: Aryanmouli Cherupalli

Theme: Agentic OS and Context Engineering

Assembles a lean context pack for an agent task: goal, constraints, source excerpts, examples, and what to leave out.

## How to trigger this skill

**Command style**

- `/context-pack-assembler`
- `/context-pack-assembler` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Context Pack Assembler for this"
- "Assembles a lean context pack for an agent task: goal, constraints, source excerpts, examples, and what to leave out."
- "Run /context-pack-assembler on my details"

**Help style** - hear what this skill does without running it:

- `/context-pack-assembler help`
- "What does /context-pack-assembler do?"
- "Explain the Context Pack Assembler skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. the task the agent must do
2. source material available
3. token or length limit

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. State the goal and success check in two lines before any source text.
2. Pick only excerpts that change a decision; cut background the agent already knows.
3. Add one good example and one anti-example with the reason each works or fails.
4. List excluded material and why, so gaps are visible not silent.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user's inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
CONTEXT PACK ASSEMBLER RESULT
Goal and success check: <...>
Included excerpts: <...>
Examples: <...>
Excluded and why: <...>
```

## Honesty rules

- Never pad a pack to look thorough; every included item must earn its tokens.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Agent must draft refund replies from a 40 page policy doc, limit about 3000 tokens, tone firm but kind.

Output:

```
CONTEXT PACK ASSEMBLER RESULT
Goal and success check: Draft refund replies that match policy; check is every claim cites a policy clause
Included excerpts: Refund windows, damaged item rule, escalation threshold, three approved reply examples
Examples: Good reply cites clause 4.2 and offers replacement; anti-example promises cash refund policy forbids
Excluded and why: Shipping history and staff roster excluded, they never change a refund decision
```
