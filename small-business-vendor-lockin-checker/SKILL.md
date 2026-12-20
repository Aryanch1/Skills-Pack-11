---
name: Small Business Vendor Lockin Checker
description: "Checks vendor lock in for a small business: data export, contract terms, switching cost, and exit rehearsal."
author: Aryanmouli Cherupalli
---

# Small Business Vendor Lockin Checker

Author: Aryanmouli Cherupalli

Theme: Durable Creator and Small Business Automation

Checks vendor lock in for a small business: data export, contract terms, switching cost, and exit rehearsal.

## How to trigger this skill

**Command style**

- `/small-business-vendor-lockin-checker`
- `/small-business-vendor-lockin-checker` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Small Business Vendor Lockin Checker for this"
- "Checks vendor lock in for a small business: data export, contract terms, switching cost, and exit rehearsal."
- "Run /small-business-vendor-lockin-checker on my details"

**Help style** - hear what this skill does without running it:

- `/small-business-vendor-lockin-checker help`
- "What does /small-business-vendor-lockin-checker do?"
- "Explain the Small Business Vendor Lockin Checker skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. vendors critical to operations
2. contracts and renewal dates
3. data each vendor holds

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Score each vendor on export quality and switching effort.
2. Read exit terms: notice periods, data return, price change clauses.
3. Estimate switching cost in days and dollars with shown arithmetic.
4. Rehearse one exit export yearly for the riskiest vendor.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user's inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
SMALL BUSINESS VENDOR LOCKIN CHECKER RESULT
Lockin scores: <...>
Exit terms summary: <...>
Switching cost estimate: <...>
Exit rehearsal: <...>
```

## Honesty rules

- If export is painful in peacetime, it will be impossible in a dispute.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Shop depending on one POS, one booking tool, and one reviews platform, renewals clustered.

Output:

```
SMALL BUSINESS VENDOR LOCKIN CHECKER RESULT
Lockin scores: POS highest risk, booking tool medium, reviews platform low
Exit terms summary: POS needs 90 day notice, data return in 30 days, price rises capped
Switching cost estimate: POS switch estimated 5 days work plus hardware, arithmetic shown
Exit rehearsal: Annual export of products, customers, and sales verified readable
```
