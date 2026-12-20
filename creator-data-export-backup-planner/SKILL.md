---
name: Creator Data Export Backup Planner
description: "Plans export and backup of creator data: audience, content, sales records, and analytics on a schedule."
author: Aryanmouli Cherupalli
---

# Creator Data Export Backup Planner

Author: Aryanmouli Cherupalli

Theme: Durable Creator and Small Business Automation

Plans export and backup of creator data: audience, content, sales records, and analytics on a schedule.

## How to trigger this skill

**Command style**

- `/creator-data-export-backup-planner`
- `/creator-data-export-backup-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Creator Data Export Backup Planner for this"
- "Plans export and backup of creator data: audience, content, sales records, and analytics on a schedule."
- "Run /creator-data-export-backup-planner on my details"

**Help style** - hear what this skill does without running it:

- `/creator-data-export-backup-planner help`
- "What does /creator-data-export-backup-planner do?"
- "Explain the Creator Data Export Backup Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. platforms holding data
2. what each platform allows exporting
3. backup storage available

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. List data per platform and the exact export path for each.
2. Set export rhythm by how fast the data changes and its value.
3. Store backups in two places, one offline or separate account.
4. Test opening exports so files are usable, not just downloaded.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user's inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
CREATOR DATA EXPORT BACKUP PLANNER RESULT
Data and export paths: <...>
Export rhythm: <...>
Backup storage: <...>
Restore test: <...>
```

## Honesty rules

- An export you have never opened is not a backup.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Creator with 20k followers, 300 videos, and sales across two platforms, no exports ever.

Output:

```
CREATOR DATA EXPORT BACKUP PLANNER RESULT
Data and export paths: Email list CSV, video masters folder, sales reports per platform
Export rhythm: List weekly, sales monthly, content archive after each publish
Backup storage: Cloud drive plus external drive kept separately
Restore test: Open list CSV and one video master from backup quarterly
```
