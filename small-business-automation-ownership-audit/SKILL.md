---
name: Small Business Automation Ownership Audit
description: "Audits who owns a small business automation: accounts, data, credentials, and what happens if the builder leaves."
author: Aryanmouli Cherupalli
---

# Small Business Automation Ownership Audit

Author: Aryanmouli Cherupalli

Theme: Durable Creator and Small Business Automation

Audits who owns a small business automation: accounts, data, credentials, and what happens if the builder leaves.

## How to trigger this skill

**Command style**

- `/small-business-automation-ownership-audit`
- `/small-business-automation-ownership-audit` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Small Business Automation Ownership Audit for this"
- "Audits who owns a small business automation: accounts, data, credentials, and what happens if the builder leaves."
- "Run /small-business-automation-ownership-audit on my details"

**Help style** - hear what this skill does without running it:

- `/small-business-automation-ownership-audit help`
- "What does /small-business-automation-ownership-audit do?"
- "Explain the Small Business Automation Ownership Audit skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. automations running today
2. who set each up
3. accounts they run under

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. List automations with owner account, data touched, and builder.
2. Flag anything running under a personal or ex contractor account.
3. Document each automation in plain words a successor can run.
4. Transfer ownership and rotate credentials where ownership is wrong.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user's inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
SMALL BUSINESS AUTOMATION OWNERSHIP AUDIT RESULT
Automation inventory: <...>
Ownership flags: <...>
Plain word docs: <...>
Transfer plan: <...>
```

## Honesty rules

- Automation the business cannot log into is a liability, not an asset.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Bakery with order alerts and review replies set up by a freelancer under personal accounts.

Output:

```
SMALL BUSINESS AUTOMATION OWNERSHIP AUDIT RESULT
Automation inventory: Order alerts, review replies, weekly sales summary with accounts listed
Ownership flags: All three run under freelancer personal accounts, flagged urgent
Plain word docs: One page each: trigger, action, where to pause it
Transfer plan: Move to business accounts, rotate keys, confirm alerts still fire
```
