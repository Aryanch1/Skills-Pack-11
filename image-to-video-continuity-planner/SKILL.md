---
name: Image To Video Continuity Planner
description: "Plans image to video generation with continuity locks: character, wardrobe, lighting, and background across clips."
author: Aryanmouli Cherupalli
---

# Image To Video Continuity Planner

Author: Aryanmouli Cherupalli

Theme: Multimodal Creator Pipelines

Plans image to video generation with continuity locks: character, wardrobe, lighting, and background across clips.

## How to trigger this skill

**Command style**

- `/image-to-video-continuity-planner`
- `/image-to-video-continuity-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Image To Video Continuity Planner for this"
- "Plans image to video generation with continuity locks: character, wardrobe, lighting, and background across clips."
- "Run /image-to-video-continuity-planner on my details"

**Help style** - hear what this skill does without running it:

- `/image-to-video-continuity-planner help`
- "What does /image-to-video-continuity-planner do?"
- "Explain the Image To Video Continuity Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. reference images
2. clips needed and order
3. what must stay identical

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Write the lock list: face, hair, wardrobe, props, lighting direction.
2. Order clips so each generation starts from the previous end frame.
3. Define reject criteria: drift in face, hands, text, or background.
4. Budget retries per clip and a fallback if a clip will not lock.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user's inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
IMAGE TO VIDEO CONTINUITY PLANNER RESULT
Continuity lock list: <...>
Clip order plan: <...>
Reject criteria: <...>
Retry budget and fallback: <...>
```

## Honesty rules

- Reject drifted clips even when they look pretty; continuity is the product.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Short film from 6 generated clips, one character in a temple setting, dawn lighting.

Output:

```
IMAGE TO VIDEO CONTINUITY PLANNER RESULT
Continuity lock list: Face, hairstyle, saffron robe, brass lamp, dawn light from the left
Clip order plan: Each clip starts from prior end frame, wide shots before close shots
Reject criteria: Face change, extra fingers, warped lamp, or daylight jump rejects the clip
Retry budget and fallback: Three retries per clip, then simplify the shot and regenerate
```
