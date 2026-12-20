---
name: AI Built UI Accessibility Audit Planner
description: "Audits AI built interfaces for accessibility: contrast, focus order, labels, and touch targets with fixes."
author: Aryanmouli Cherupalli
---

# AI Built UI Accessibility Audit Planner

Author: Aryanmouli Cherupalli

Theme: Vibe Coding To Production

Audits AI built interfaces for accessibility: contrast, focus order, labels, and touch targets with fixes.

## How to trigger this skill

**Command style**

- `/ai-built-ui-accessibility-audit-planner`
- `/ai-built-ui-accessibility-audit-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use AI Built UI Accessibility Audit Planner for this"
- "Audits AI built interfaces for accessibility: contrast, focus order, labels, and touch targets with fixes."
- "Run /ai-built-ui-accessibility-audit-planner on my details"

**Help style** - hear what this skill does without running it:

- `/ai-built-ui-accessibility-audit-planner help`
- "What does /ai-built-ui-accessibility-audit-planner do?"
- "Explain the AI Built UI Accessibility Audit Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. app screens or screenshots
2. audience needs
3. platforms supported

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Check contrast and text scaling on every screen state.
2. Walk focus order by keyboard and note traps or invisible focus.
3. Verify labels for icons, inputs, and images a screen reader meets.
4. Measure touch targets and list fixes by user impact.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user's inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
AI BUILT UI ACCESSIBILITY AUDIT PLANNER RESULT
Contrast and scaling: <...>
Focus order findings: <...>
Label findings: <...>
Touch target fixes: <...>
```

## Honesty rules

- Pretty is not accessible; test with keyboard and zoom, not eyes alone.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: AI built fitness app, light gray text on white, icon only buttons, small tap areas.

Output:

```
AI BUILT UI ACCESSIBILITY AUDIT PLANNER RESULT
Contrast and scaling: Gray body text fails contrast, layout breaks at 200 percent zoom
Focus order findings: Modal traps focus with no visible indicator
Label findings: Icon buttons unlabeled, chart images have no text alternative
Touch target fixes: Enlarge bottom bar targets first, then list row actions
```
