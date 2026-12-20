---
name: Creator B Roll Voiceover Matching Planner
description: "Matches b-roll to voiceover lines so visuals prove what the voice claims instead of decorating it."
author: Aryanmouli Cherupalli
---

# Creator B Roll Voiceover Matching Planner

Author: Aryanmouli Cherupalli

Theme: Multimodal Creator Pipelines

Matches b-roll to voiceover lines so visuals prove what the voice claims instead of decorating it.

## How to trigger this skill

**Command style**

- `/creator-broll-voiceover-matching-planner`
- `/creator-broll-voiceover-matching-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Creator B Roll Voiceover Matching Planner for this"
- "Matches b-roll to voiceover lines so visuals prove what the voice claims instead of decorating it."
- "Run /creator-broll-voiceover-matching-planner on my details"

**Help style** - hear what this skill does without running it:

- `/creator-broll-voiceover-matching-planner help`
- "What does /creator-broll-voiceover-matching-planner do?"
- "Explain the Creator B Roll Voiceover Matching Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. voiceover script
2. b-roll library contents
3. claims that need proof

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Tag each script line: claim, story, transition, or call to action.
2. Match claim lines to proof visuals, story lines to scene visuals.
3. List gaps where no honest visual exists and reshoot or rewrite.
4. Sequence matches so no clip repeats within one video.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user's inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
CREATOR B ROLL VOICEOVER MATCHING PLANNER RESULT
Line tags: <...>
Visual matches: <...>
Gap list: <...>
Sequence rules: <...>
```

## Honesty rules

- Never use b-roll that implies a result the voiceover cannot prove.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Fitness creator voiceover about a 30 day routine, library of gym clips, before photos exist.

Output:

```
CREATOR B ROLL VOICEOVER MATCHING PLANNER RESULT
Line tags: Opening claim, three story beats, proof line, call to action tagged
Visual matches: Proof line matched to dated progress photos, story lines to training clips
Gap list: No clip for rest day routine; film it or cut the line
Sequence rules: No clip reused, strongest proof visual saved for the claim line
```
