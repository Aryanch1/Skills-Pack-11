---
name: Agent Rate Limit Policy Designer
description: "Designs rate limits for agents calling APIs: bursts, backoff, queueing, and fairness across users."
author: Aryanmouli Cherupalli
---

# Agent Rate Limit Policy Designer

Author: Aryanmouli Cherupalli

Theme: Agent Infrastructure and MCP

Designs rate limits for agents calling APIs: bursts, backoff, queueing, and fairness across users.

## How to trigger this skill

**Command style**

- `/agent-rate-limit-policy-designer`
- `/agent-rate-limit-policy-designer` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Agent Rate Limit Policy Designer for this"
- "Designs rate limits for agents calling APIs: bursts, backoff, queueing, and fairness across users."
- "Run /agent-rate-limit-policy-designer on my details"

**Help style** - hear what this skill does without running it:

- `/agent-rate-limit-policy-designer help`
- "What does /agent-rate-limit-policy-designer do?"
- "Explain the Agent Rate Limit Policy Designer skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. APIs the agent calls and their limits
2. peak usage pattern
3. what users experience when limited

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Map each API limit and set agent limits safely below them.
2. Design backoff with jitter and a retry cap that ends in honesty.
3. Queue low priority work instead of failing it during peaks.
4. Reserve fairness slices so one heavy user cannot starve others.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user's inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
AGENT RATE LIMIT POLICY DESIGNER RESULT
Limit map: <...>
Backoff and retry rules: <...>
Queue design: <...>
Fairness slices: <...>
```

## Honesty rules

- Never retry in a tight loop against a rate limited API.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Agent enriching leads via an API allowing 100 calls per minute, morning peaks hit 300.

Output:

```
AGENT RATE LIMIT POLICY DESIGNER RESULT
Limit map: API allows 100 per minute, agent self limits to 80 to leave headroom
Backoff and retry rules: Exponential backoff with jitter, max 4 retries, then report failure
Queue design: Morning overflow queues with estimated completion shown to users
Fairness slices: Per user cap of 20 calls per minute inside the shared budget
```
