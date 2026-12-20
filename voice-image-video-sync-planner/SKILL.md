---
name: Voice Image Video Sync Planner
description: "Plans sync between voiceover, images, and video cuts so beats land together instead of drifting."
author: Aryanmouli Cherupalli
---

# Voice Image Video Sync Planner

Author: Aryanmouli Cherupalli

Theme: Multimodal Creator Pipelines

Plans sync between voiceover, images, and video cuts so beats land together instead of drifting.

## How to trigger this skill

**Command style**

- `/voice-image-video-sync-planner`
- `/voice-image-video-sync-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Voice Image Video Sync Planner for this"
- "Plans sync between voiceover, images, and video cuts so beats land together instead of drifting."
- "Run /voice-image-video-sync-planner on my details"

**Help style** - hear what this skill does without running it:

- `/voice-image-video-sync-planner help`
- "What does /voice-image-video-sync-planner do?"
- "Explain the Voice Image Video Sync Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. voiceover script with timing
2. images or clips available
3. target length and platform

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Break voiceover into beats and assign one visual per beat.
2. Set cut rules: cut on breath, keyword, or reveal, never mid word.
3. Plan caption timing from the same beat map, not a separate pass.
4. Add a drift check at 25, 50, and 75 percent of runtime.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user's inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
VOICE IMAGE VIDEO SYNC PLANNER RESULT
Beat map: <...>
Cut rules: <...>
Caption timing: <...>
Drift checks: <...>
```

## Honesty rules

- Never stretch visuals silently to fill audio; fix the beat map instead.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: 45 second product video, voiceover recorded, 12 product photos, captions required.

Output:

```
VOICE IMAGE VIDEO SYNC PLANNER RESULT
Beat map: Nine beats of about 5 seconds, one photo assigned per beat
Cut rules: Cut on keyword reveals, hold hero shot through price line
Caption timing: Captions generated from beat timestamps, max two lines on screen
Drift checks: Verify sync at 11, 22, and 34 seconds before export
```
