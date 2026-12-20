---
name: Prototype Secret Scan Playbook Builder
description: "Builds a secret scan playbook for prototypes: find leaked keys, rotate them, and stop the next leak."
author: Aryanmouli Cherupalli
---

# Prototype Secret Scan Playbook Builder

Author: Aryanmouli Cherupalli

Theme: Vibe Coding To Production

Builds a secret scan playbook for prototypes: find leaked keys, rotate them, and stop the next leak.

## How to trigger this skill

**Command style**

- `/prototype-secret-scan-playbook-builder`
- `/prototype-secret-scan-playbook-builder` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Prototype Secret Scan Playbook Builder for this"
- "Builds a secret scan playbook for prototypes: find leaked keys, rotate them, and stop the next leak."
- "Run /prototype-secret-scan-playbook-builder on my details"

**Help style** - hear what this skill does without running it:

- `/prototype-secret-scan-playbook-builder help`
- "What does /prototype-secret-scan-playbook-builder do?"
- "Explain the Prototype Secret Scan Playbook Builder skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. repo and hosting locations
2. services with keys
3. who has seen the code

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Scan repo, history, and build logs for keys and tokens.
2. Rotate anything found; deleting the line is not enough.
3. Move secrets to environment variables with a template file.
4. Add pre commit and CI scans so leaks block before publishing.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user's inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
PROTOTYPE SECRET SCAN PLAYBOOK BUILDER RESULT
Scan locations: <...>
Rotation steps: <...>
Secret storage setup: <...>
Prevention gates: <...>
```

## Honesty rules

- A leaked key is compromised forever until rotated, even if deleted.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Prototype repo shared publicly for a week with a payment test key and a database URL inside.

Output:

```
PROTOTYPE SECRET SCAN PLAYBOOK BUILDER RESULT
Scan locations: Repo files, full git history, build logs, and shared screenshots
Rotation steps: Payment key and database password rotated first, old ones revoked
Secret storage setup: Environment variables per environment, example file with blanks
Prevention gates: Pre commit scan locally and CI scan blocking merges
```
