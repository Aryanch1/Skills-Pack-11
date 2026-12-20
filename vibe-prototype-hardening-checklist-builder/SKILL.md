---
name: Vibe Prototype Hardening Checklist Builder
description: "Turns a vibe coded prototype into a hardening checklist: auth, data, errors, and deploy safety in order."
author: Aryanmouli Cherupalli
---

# Vibe Prototype Hardening Checklist Builder

Author: Aryanmouli Cherupalli

Theme: Vibe Coding To Production

Turns a vibe coded prototype into a hardening checklist: auth, data, errors, and deploy safety in order.

## How to trigger this skill

**Command style**

- `/vibe-prototype-hardening-checklist-builder`
- `/vibe-prototype-hardening-checklist-builder` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Vibe Prototype Hardening Checklist Builder for this"
- "Turns a vibe coded prototype into a hardening checklist: auth, data, errors, and deploy safety in order."
- "Run /vibe-prototype-hardening-checklist-builder on my details"

**Help style** - hear what this skill does without running it:

- `/vibe-prototype-hardening-checklist-builder help`
- "What does /vibe-prototype-hardening-checklist-builder do?"
- "Explain the Vibe Prototype Hardening Checklist Builder skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. what the prototype does
2. stack and hosting
3. who will use it first

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Inventory what exists: screens, data, auth, external calls.
2. Order hardening by risk: secrets and data loss before polish.
3. Write a check per item with a pass signal a non expert can verify.
4. Set a ship gate: items that must pass before real users arrive.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user's inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
VIBE PROTOTYPE HARDENING CHECKLIST BUILDER RESULT
Prototype inventory: <...>
Risk ordered checklist: <...>
Pass signals: <...>
Ship gate: <...>
```

## Honesty rules

- Never call a prototype production ready because it demos well.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: AI built booking app for a salon, hosted on a free tier, real customers next month.

Output:

```
VIBE PROTOTYPE HARDENING CHECKLIST BUILDER RESULT
Prototype inventory: Booking screens, customer table, no auth yet, email via test key
Risk ordered checklist: Real keys secured, backups on, auth added, error pages, then polish
Pass signals: Restore a backup once, log in as customer, break a form safely
Ship gate: No real bookings until auth, backups, and key rotation pass
```
