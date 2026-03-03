# Phase 2: Consolidation Protocol (CLS Dual System)

> Analogy: Hippocampus (CLAUDE.md activity stream) = fast encoding, limited capacity.
> Neocortex (memory/ topic files) = slow consolidation, stable long-term storage.
> Session-end consolidation = sleep replay that transfers memories to stable storage.

## When to Run

- **Automatic**: End of every session (user says goodbye, /exit, or conversation naturally concludes)
- **Manual**: User says `/consolidate`

## Consolidation Checklist

### Step 1: Scan Activity Stream

Read all activity log entries from the current session in CLAUDE.md.

### Step 2: Extract Reusable Knowledge

For each entry, ask: "Would a future Claude session benefit from knowing this?"

**Extract to topic file when:**
- Bug pattern that could recur
- Architecture decision and its rationale
- Configuration value that's hard to find
- Third-party API quirk or undocumented behavior
- Deployment procedure with gotchas
- Security vulnerability pattern

**Keep as activity log only when:**
- One-time task (e.g., "created initial project")
- Routine deployment without surprises
- Simple feature addition with no traps

### Step 3: Update Topic Files

For each extracted piece of knowledge:
1. Identify the correct topic file (or create a new one if no existing file covers this project/domain)
2. Add the knowledge to the appropriate section (Architecture, Key Knowledge, Pitfalls, etc.)
3. Update the topic file's `Last modified` date

### Step 4: Evaluate Top Traps

If a new trap or pitfall was discovered:
1. Assess severity: `[CRIT]`, `[HIGH]`, or `[MED]`
2. Check if it qualifies for the Top N list in MEMORY.md (more severe than the lowest-ranked existing trap?)
3. If yes, add it with temporal provenance: `[date discovered, status]`
4. Link to the relevant topic file

### Step 5: Add TCM Contiguity Links

For events that are causally connected:
1. Add `[<--follows event-description]` markers
2. Update the Temporal Adjacency Graph in MEMORY.md if a new causal chain is forming

### Step 6: Update Behavioral Disciplines

If a new "hard-won lesson" was learned this session:
1. Add to the Behavioral Disciplines section in MEMORY.md
2. Format: `### Rule Name [date discovered, stability]`
3. Bold the rule statement, then add the lesson context below

## What Makes Good Consolidated Knowledge

| Good (Extract) | Bad (Skip) |
|----------------|------------|
| "Docker on NAS requires `/usr/local/bin/docker` — not in PATH" | "Deployed version 2.3.1 to production" |
| "Daton API returns duplicate rows — always deduplicate" | "Added login button to header" |
| "gunicorn crashes on macOS fork — use waitress instead" | "Ran npm install" |

## After Consolidation

Proceed to Phase 4 (Strength Update) — see [strength-tracking.md](strength-tracking.md).
