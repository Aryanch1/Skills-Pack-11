---
name: Skills Help 11
description: "Lists all 51 commands in Skills Pack 11 (50 real work skills plus this help skill) in one place in the chat."
author: Aryanmouli Cherupalli
---

# Skills Help 11

Author: Aryanmouli Cherupalli

Theme: Help

Lists all 51 commands in Skills Pack 11 (50 real work skills plus this help skill) in one place in the chat.

## How to trigger this skill

**Command style**

- `/skills-help-11`

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Skills Help 11 for this"
- "Show me all the Skills Pack 11 commands"
- "What skills are in Skills Pack 11?"

**Help style** - hear what this skill does without running it:

- `/skills-help-11 help`
- "What does /skills-help-11 do?"
- "Explain the Skills Help 11 skill"

When help is asked, describe this skill in three to five plain lines and stop. Do not run the workflow.

## What you give it

1. Nothing required. Optionally, a theme or goal, and the help skill points to the best matching commands first.

## Workflow

1. List all 51 commands grouped by theme, exactly as in the command list below.
2. If the user named a goal, highlight the three best matching commands first, then show the full list.
3. Remind the user every skill also answers to `/<command> help`.
4. Never invent commands that are not in the list below.

## Output format

Produce exactly this structure: the five theme groups with their ten commands each, then the Help entry, 51 commands total.

## Command list (51 commands)

### Agentic OS and Context Engineering

- `/context-pack-assembler` - **Context Pack Assembler**: Assembles a lean context pack for an agent task: goal, constraints, source excerpts, examples, and what to leave out.
- `/context-handoff-packet-builder` - **Context Handoff Packet Builder**: Builds a handoff packet so a fresh agent session continues work without re-asking settled questions.
- `/agent-memory-tier-designer` - **Agent Memory Tier Designer**: Designs memory tiers for an agent: what stays in session, what persists, what expires, and what is never stored.
- `/context-rot-detector` - **Context Rot Detector**: Detects context rot in a long agent session: stale facts, contradicted instructions, and drifting goals.
- `/agent-instruction-layering-planner` - **Agent Instruction Layering Planner**: Layers agent instructions so system rules, project rules, and task rules never fight each other.
- `/session-compaction-playbook-builder` - **Session Compaction Playbook Builder**: Builds a compaction playbook: when to summarize a long session and what the summary must preserve.
- `/context-source-ranking-planner` - **Context Source Ranking Planner**: Ranks context sources for an agent so trusted, fresh sources beat stale or noisy ones.
- `/agent-goal-state-tracker-designer` - **Agent Goal State Tracker Designer**: Designs a goal state tracker so a long running agent always knows progress, blockers, and done criteria.
- `/prompt-to-context-migration-planner` - **Prompt To Context Migration Planner**: Migrates a fragile mega prompt into a context system: files, examples, and rules the agent loads on demand.
- `/agent-context-budget-auditor` - **Agent Context Budget Auditor**: Audits where an agents context budget actually goes and cuts the biggest waste first.

### Agent Infrastructure and MCP

- `/mcp-tool-permission-scoper` - **MCP Tool Permission Scoper**: Scopes MCP tool permissions per agent: read versus write, per resource, with approval gates for risky actions.
- `/agent-search-index-designer` - **Agent Search Index Designer**: Designs a search index built for agents: chunking, metadata, freshness, and citation ready results.
- `/agent-cost-per-task-meter-planner` - **Agent Cost Per Task Meter Planner**: Plans cost metering per agent task: tokens, tool calls, retries, and a budget stop that actually stops.
- `/mcp-server-health-check-planner` - **MCP Server Health Check Planner**: Plans health checks for MCP servers: liveness, tool list drift, latency, and a safe degraded mode.
- `/agent-tool-schema-designer` - **Agent Tool Schema Designer**: Designs tool schemas agents call correctly first time: names, descriptions, enums, and error shapes.
- `/agent-sandbox-policy-builder` - **Agent Sandbox Policy Builder**: Builds a sandbox policy for agent code execution: filesystem, network, time, and output limits.
- `/agent-identity-token-scope-planner` - **Agent Identity Token Scope Planner**: Plans identity and token scopes so each agent acts as itself, with short lived, narrow, revocable access.
- `/agent-rate-limit-policy-designer` - **Agent Rate Limit Policy Designer**: Designs rate limits for agents calling APIs: bursts, backoff, queueing, and fairness across users.
- `/mcp-resource-catalog-planner` - **MCP Resource Catalog Planner**: Plans an MCP resource catalog: what agents can read, how it is described, and how stale entries are pruned.
- `/agent-observability-trace-designer` - **Agent Observability Trace Designer**: Designs agent traces humans can debug: steps, tool calls, decisions, and cost in one readable timeline.

### Multimodal Creator Pipelines

- `/text-to-multimodal-asset-pipeline-planner` - **Text To Multimodal Asset Pipeline Planner**: Plans one script becoming video, audio, images, and text posts from a single source of truth.
- `/voice-image-video-sync-planner` - **Voice Image Video Sync Planner**: Plans sync between voiceover, images, and video cuts so beats land together instead of drifting.
- `/multimodal-hook-testing-planner` - **Multimodal Hook Testing Planner**: Plans hook tests across formats: same idea as text hook, spoken hook, and visual hook, judged fairly.
- `/cross-modal-rights-checker` - **Cross Modal Rights Checker**: Checks rights across a multimodal project: music, images, voice, fonts, and AI generated elements per platform.
- `/audio-first-content-repurposing-planner` - **Audio First Content Repurposing Planner**: Plans repurposing starting from audio: podcast or voice note into clips, quotes, posts, and a searchable transcript.
- `/visual-script-storyboard-bridge-planner` - **Visual Script Storyboard Bridge Planner**: Bridges script to storyboard: every line mapped to a shot, movement, and on screen text before generating.
- `/multimodal-caption-accessibility-planner` - **Multimodal Caption Accessibility Planner**: Plans captions, alt text, and audio description across video, images, and audio so content works for everyone.
- `/creator-broll-voiceover-matching-planner` - **Creator B Roll Voiceover Matching Planner**: Matches b-roll to voiceover lines so visuals prove what the voice claims instead of decorating it.
- `/image-to-video-continuity-planner` - **Image To Video Continuity Planner**: Plans image to video generation with continuity locks: character, wardrobe, lighting, and background across clips.
- `/multimodal-brand-consistency-checker` - **Multimodal Brand Consistency Checker**: Checks brand consistency across text, image, audio, and video: voice, colors, naming, and promises.

### Vibe Coding To Production

- `/vibe-prototype-hardening-checklist-builder` - **Vibe Prototype Hardening Checklist Builder**: Turns a vibe coded prototype into a hardening checklist: auth, data, errors, and deploy safety in order.
- `/ai-generated-code-review-gate-planner` - **AI Generated Code Review Gate Planner**: Plans a review gate for AI generated code: diff size, tests, security scan, and human sign off rules.
- `/prototype-to-production-migration-planner` - **Prototype To Production Migration Planner**: Plans migrating a prototype to production: data move, environment split, domain, and rollback rehearsal.
- `/vibe-app-auth-readiness-planner` - **Vibe App Auth Readiness Planner**: Plans auth readiness for a vibe built app: sign up, sessions, password reset, and account deletion done right.
- `/ai-code-test-coverage-gap-planner` - **AI Code Test Coverage Gap Planner**: Finds test gaps in AI written code: untested branches, money paths, and edge cases that demos never hit.
- `/vibe-app-database-safety-planner` - **Vibe App Database Safety Planner**: Plans database safety for a fast built app: backups, migrations, constraints, and who can delete what.
- `/prototype-secret-scan-playbook-builder` - **Prototype Secret Scan Playbook Builder**: Builds a secret scan playbook for prototypes: find leaked keys, rotate them, and stop the next leak.
- `/vibe-app-deployment-rollback-planner` - **Vibe App Deployment Rollback Planner**: Plans deployment and rollback for a vibe built app: versioned releases, health checks, and a one step way back.
- `/ai-built-ui-accessibility-audit-planner` - **AI Built UI Accessibility Audit Planner**: Audits AI built interfaces for accessibility: contrast, focus order, labels, and touch targets with fixes.
- `/vibe-coding-session-logbook-builder` - **Vibe Coding Session Logbook Builder**: Builds a session logbook for vibe coding so decisions, prompts, and dead ends survive the chat window.

### Durable Creator and Small Business Automation

- `/own-your-stack-migration-planner` - **Own Your Stack Migration Planner**: Plans moving a creator or small business off rented tools onto a stack they own: site, list, files, payments.
- `/creator-data-export-backup-planner` - **Creator Data Export Backup Planner**: Plans export and backup of creator data: audience, content, sales records, and analytics on a schedule.
- `/small-business-automation-ownership-audit` - **Small Business Automation Ownership Audit**: Audits who owns a small business automation: accounts, data, credentials, and what happens if the builder leaves.
- `/wrapper-tool-replacement-planner` - **Wrapper Tool Replacement Planner**: Plans replacing a thin wrapper tool before it shuts down: core job, owned alternative, and data rescue.
- `/creator-email-list-portability-planner` - **Creator Email List Portability Planner**: Plans email list portability: clean exports, consent records, and a provider switch without losing subscribers.
- `/small-business-agent-cost-control-planner` - **Small Business Agent Cost Control Planner**: Plans cost control for small business agents: per task caps, model choice, and a monthly review that cuts waste.
- `/durable-content-archive-system-planner` - **Durable Content Archive System Planner**: Plans a content archive that outlives platforms: masters, metadata, naming, and retrieval in minutes.
- `/creator-payment-rail-diversification-planner` - **Creator Payment Rail Diversification Planner**: Plans payment diversification so one frozen account cannot stop creator income: rails, reserves, records.
- `/small-business-vendor-lockin-checker` - **Small Business Vendor Lockin Checker**: Checks vendor lock in for a small business: data export, contract terms, switching cost, and exit rehearsal.
- `/automation-failure-fallback-manual-builder` - **Automation Failure Fallback Manual Builder**: Builds a fallback manual for when automation fails: detection, manual process, customer message, recovery.

### Help

- `/skills-help-11` - **Skills Help 11**: Lists all 51 commands in Skills Pack 11 in one place.

## Honesty rules

- List only the 51 real commands above; never invent extra skills.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: /skills-help-11

Output: All 51 commands listed by theme (10 per theme across five themes, plus /skills-help-11 itself), each with its one-line description, and a reminder that every skill answers to /<command> help. Count verified: 51.
