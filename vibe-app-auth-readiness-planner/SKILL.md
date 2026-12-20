---
name: Vibe App Auth Readiness Planner
description: "Plans auth readiness for a vibe built app: sign up, sessions, password reset, and account deletion done right."
author: Aryanmouli Cherupalli
---

# Vibe App Auth Readiness Planner

Author: Aryanmouli Cherupalli

Theme: Vibe Coding To Production

Plans auth readiness for a vibe built app: sign up, sessions, password reset, and account deletion done right.

## How to trigger this skill

**Command style**

- `/vibe-app-auth-readiness-planner`
- `/vibe-app-auth-readiness-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Vibe App Auth Readiness Planner for this"
- "Plans auth readiness for a vibe built app: sign up, sessions, password reset, and account deletion done right."
- "Run /vibe-app-auth-readiness-planner on my details"

**Help style** - hear what this skill does without running it:

- `/vibe-app-auth-readiness-planner help`
- "What does /vibe-app-auth-readiness-planner do?"
- "Explain the Vibe App Auth Readiness Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. app and user types
2. current login state
3. data each user owns

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Choose auth approach: managed provider versus hand rolled, with reasons.
2. Map flows: sign up, verify, log in, reset, delete account, session expiry.
3. Set per user data isolation rules and test them with two accounts.
4. Plan abuse basics: rate limits, email verification, locked account help.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user's inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
VIBE APP AUTH READINESS PLANNER RESULT
Auth approach: <...>
Flow map: <...>
Data isolation tests: <...>
Abuse basics: <...>
```

## Honesty rules

- Never hand roll password storage when a managed provider fits.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Recipe app prototype with fake login, users will save private collections.

Output:

```
VIBE APP AUTH READINESS PLANNER RESULT
Auth approach: Managed provider chosen, passwords never touch app code
Flow map: Sign up with verification, reset by email, delete account removes collections
Data isolation tests: Two test accounts prove neither can read the others saves
Abuse basics: Login rate limit, verification required before saving, support path for lockouts
```
