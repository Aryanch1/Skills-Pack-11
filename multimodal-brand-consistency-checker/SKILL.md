---
name: Multimodal Brand Consistency Checker
description: "Checks brand consistency across text, image, audio, and video: voice, colors, naming, and promises."
author: Aryanmouli Cherupalli
---

# Multimodal Brand Consistency Checker

Author: Aryanmouli Cherupalli

Theme: Multimodal Creator Pipelines

Checks brand consistency across text, image, audio, and video: voice, colors, naming, and promises.

## How to trigger this skill

**Command style**

- `/multimodal-brand-consistency-checker`
- `/multimodal-brand-consistency-checker` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Multimodal Brand Consistency Checker for this"
- "Checks brand consistency across text, image, audio, and video: voice, colors, naming, and promises."
- "Run /multimodal-brand-consistency-checker on my details"

**Help style** - hear what this skill does without running it:

- `/multimodal-brand-consistency-checker help`
- "What does /multimodal-brand-consistency-checker do?"
- "Explain the Multimodal Brand Consistency Checker skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. brand rules or examples
2. recent assets across formats
3. channels checked

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Extract checkable brand rules per format from the examples.
2. Score recent assets format by format against those rules.
3. Flag promise drift: claims stronger in ads than in product pages.
4. Prioritize fixes by audience visibility, not by ease.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user's inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
MULTIMODAL BRAND CONSISTENCY CHECKER RESULT
Brand rules by format: <...>
Asset scores: <...>
Promise drift flags: <...>
Fix priority: <...>
```

## Honesty rules

- Judge against the brands own stated rules, never personal taste alone.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Small skincare brand with videos, product photos, podcast ads, and a shop page.

Output:

```
MULTIMODAL BRAND CONSISTENCY CHECKER RESULT
Brand rules by format: Calm voice in audio, warm light in photos, no miracle words anywhere
Asset scores: Video and photos pass, podcast ad uses a banned miracle claim
Promise drift flags: Ad promises results in 7 days, product page says 4 to 6 weeks
Fix priority: Re-record ad line first, then align shop page wording
```
