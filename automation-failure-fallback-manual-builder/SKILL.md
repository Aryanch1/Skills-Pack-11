---
name: Automation Failure Fallback Manual Builder
description: "Builds a fallback manual for when automation fails: detection, manual process, customer message, recovery."
author: Aryanmouli Cherupalli
---

# Automation Failure Fallback Manual Builder

Author: Aryanmouli Cherupalli

Theme: Durable Creator and Small Business Automation

Builds a fallback manual for when automation fails: detection, manual process, customer message, recovery.

## How to trigger this skill

**Command style**

- `/automation-failure-fallback-manual-builder`
- `/automation-failure-fallback-manual-builder` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Automation Failure Fallback Manual Builder for this"
- "Builds a fallback manual for when automation fails: detection, manual process, customer message, recovery."
- "Run /automation-failure-fallback-manual-builder on my details"

**Help style** - hear what this skill does without running it:

- `/automation-failure-fallback-manual-builder help`
- "What does /automation-failure-fallback-manual-builder do?"
- "Explain the Automation Failure Fallback Manual Builder skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. automations customers depend on
2. failure signs
3. staff who would step in

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. List customer facing automations and their failure symptoms.
2. Write the manual process for each in steps staff can follow.
3. Draft honest customer messages for outage and recovery.
4. Define recovery checks so automation resumes without duplicates.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user's inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
AUTOMATION FAILURE FALLBACK MANUAL BUILDER RESULT
Automation failure list: <...>
Manual processes: <...>
Customer messages: <...>
Recovery checks: <...>
```

## Honesty rules

- Customers forgive outages faster than silence; communicate before they ask.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Ecommerce shop with automated order confirmations, shipping labels, and refund emails.

Output:

```
AUTOMATION FAILURE FALLBACK MANUAL BUILDER RESULT
Automation failure list: Confirmations, labels, refund emails with symptoms each
Manual processes: Staff send confirmations from template, print labels manually
Customer messages: Delay notice with new timeline, recovery note when fixed
Recovery checks: Reconcile manual orders before automation resumes to avoid duplicates
```
