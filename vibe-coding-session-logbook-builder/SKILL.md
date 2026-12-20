---
name: Vibe Coding Session Logbook Builder
description: "Builds a session logbook for vibe coding so decisions, prompts, and dead ends survive the chat window."
author: Aryanmouli Cherupalli
---

# Vibe Coding Session Logbook Builder

Author: Aryanmouli Cherupalli

Theme: Vibe Coding To Production

Builds a session logbook for vibe coding so decisions, prompts, and dead ends survive the chat window.

## How to trigger this skill

**Command style**

- `/vibe-coding-session-logbook-builder`
- `/vibe-coding-session-logbook-builder` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Vibe Coding Session Logbook Builder for this"
- "Builds a session logbook for vibe coding so decisions, prompts, and dead ends survive the chat window."
- "Run /vibe-coding-session-logbook-builder on my details"

**Help style** - hear what this skill does without running it:

- `/vibe-coding-session-logbook-builder help`
- "What does /vibe-coding-session-logbook-builder do?"
- "Explain the Vibe Coding Session Logbook Builder skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. project being built
2. session length and tools
3. what keeps getting forgotten

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Log per session: goal, what shipped, what broke, what was decided.
2. Record prompts that worked verbatim with the result they produced.
3. Keep a dead ends list so failed approaches are not retried blindly.
4. End each entry with next session starting point in one line.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user's inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
VIBE CODING SESSION LOGBOOK BUILDER RESULT
Session entry format: <...>
Prompt record: <...>
Dead ends list: <...>
Next starting point: <...>
```

## Honesty rules

- Log decisions the same day; reconstructed memory invents reasons.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Solo builder shipping a habit app in nightly AI sessions, forgetting why choices were made.

Output:

```
VIBE CODING SESSION LOGBOOK BUILDER RESULT
Session entry format: Date, goal, shipped, broke, decided, each in one or two lines
Prompt record: Working prompts saved with file changed and result seen
Dead ends list: Two failed sync approaches recorded with why they failed
Next starting point: Start at streak calculation test, file named, first step written
```
