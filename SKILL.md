---
name: kiki-memory
description: Use when starting or ending a session, managing persistent memory across conversations, or when user says /memory-init, /consolidate, or /memory-status
---

# Kiki Memory — Bionic Temporal Memory System

A neuroscience-inspired persistent memory system for Claude Code. CLAUDE.md serves as working memory (hippocampus), while `memory/` directory provides long-term cortical storage organized by semantic topic.

## The 4 Phases

| Phase | When | What | Reference |
|-------|------|------|-----------|
| 1. Encode | During tasks | Write activity log, tag severity | Inline below |
| 2. Consolidate | Session end | Extract reusable knowledge to topic files | [protocol/consolidation.md](protocol/consolidation.md) |
| 3. Decay | Day start | Logarithmic temporal compression | [protocol/temporal-compression.md](protocol/temporal-compression.md) |
| 4. Strength Update | Session end | SS/RS tracking per topic file | [protocol/strength-tracking.md](protocol/strength-tracking.md) |

## Phase 1: Encoding (Always Active)

On **task start**, append to CLAUDE.md activity stream:
```
- MM-DD | project-name | description | in-progress
```

On **task end**, update status to `completed` or `failed`.

**Surprise markers** (stronger encoding = longer retention):
- `[!CRIT]` — Production incidents, data loss, security vulnerabilities
- `[!HIGH]` — Architecture changes, hard-to-debug issues
- No marker — Routine tasks

**Causal linking** (TCM contiguity):
- Append `[<--follows previous-event]` when current event is caused by a prior event

## Phase 2-4: Session End

Run the full consolidation protocol. See [protocol/consolidation.md](protocol/consolidation.md) for the detailed checklist.

## Commands

### `/memory-init` — Initialize Memory System

1. Create `memory/` directory in the project's auto-memory path
2. Copy [MEMORY.md template](templates/MEMORY.md.template) to `memory/MEMORY.md`
3. Ask user which projects they actively work on
4. For each project, create a topic file from [topic template](templates/topic-file.md.template)
5. Inject the [working memory section](templates/CLAUDE.md.template) into the project's CLAUDE.md
6. Create `memory/activity-log-archive.md` from [archive template](templates/activity-log-archive.md.template)

### `/consolidate` — Force Consolidation

Run Phase 2 (consolidation) + Phase 4 (strength update) immediately, without waiting for session end.

### `/memory-status` — Report Memory State

Display: topic file index with SS/RS, current activity stream entries, active blockers, and any overdue decay operations.
