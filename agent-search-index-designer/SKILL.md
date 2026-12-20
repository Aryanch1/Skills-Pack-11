---
name: Agent Search Index Designer
description: "Designs a search index built for agents: chunking, metadata, freshness, and citation ready results."
author: Aryanmouli Cherupalli
---

# Agent Search Index Designer

Author: Aryanmouli Cherupalli

Theme: Agent Infrastructure and MCP

Designs a search index built for agents: chunking, metadata, freshness, and citation ready results.

## How to trigger this skill

**Command style**

- `/agent-search-index-designer`
- `/agent-search-index-designer` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Agent Search Index Designer for this"
- "Designs a search index built for agents: chunking, metadata, freshness, and citation ready results."
- "Run /agent-search-index-designer on my details"

**Help style** - hear what this skill does without running it:

- `/agent-search-index-designer help`
- "What does /agent-search-index-designer do?"
- "Explain the Agent Search Index Designer skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. content to be searched
2. questions agents must answer
3. update frequency

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Choose chunk size and overlap by content type, not one global setting.
2. Define metadata per chunk: source, date, owner, permission level.
3. Plan freshness: reindex triggers and stale result labeling.
4. Require results to carry citations an agent can quote verbatim.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user's inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
AGENT SEARCH INDEX DESIGNER RESULT
Chunking plan: <...>
Metadata schema: <...>
Freshness plan: <...>
Citation format: <...>
```

## Honesty rules

- Never index content the agent is not permitted to reveal to its users.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Internal docs wiki, 5000 pages, agents answer policy questions, pages change weekly.

Output:

```
AGENT SEARCH INDEX DESIGNER RESULT
Chunking plan: Policy pages chunked by heading, 400 tokens, small overlap for context
Metadata schema: Page title, section, updated date, owner, access level per chunk
Freshness plan: Reindex on page save; results older than 90 days labeled possibly stale
Citation format: Quote plus page and section so answers can be verified
```
