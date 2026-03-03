# Phase 4: Strength Tracking (Bjork Dual Strength + FSRS)

> Based on Bjork & Bjork (1992) New Theory of Disuse and the Free Spaced Repetition Scheduler.

## Core Concepts

**Storage Strength (SS)**: How well-encoded a memory is. Increases with each access. Does not decay.

**Retrieval Strength (RS)**: How easily a memory can be retrieved right now. Decays with time, boosted by access.

**Key insight**: Accessing a topic file with low RS (long time since last access) produces a **larger SS gain** — this is the "desirable difficulty" effect from FSRS.

## Topic Index Table Schema

In MEMORY.md, maintain this index:

```markdown
| File | Content | Last Modified | Accesses | SS |
|------|---------|:------------:|:--------:|:--:|
| project-a.md | Description | MM-DD | 5 | HIGH |
| project-b.md | Description | MM-DD | 2 | MED |
```

## SS Thresholds

| Accesses | SS Level |
|:--------:|:--------:|
| 1 | LOW |
| 2-3 | MED |
| 4-6 | HIGH |
| 7+ | VERY HIGH |

## Retrieval Strength Formula

```
retrieval_strength = access_count × recency_factor
```

| Last Modified | Recency Factor |
|:------------:|:--------------:|
| Today | 1.0 |
| Yesterday | 0.8 |
| This week | 0.5 |
| This month | 0.2 |
| Older | 0.1 |

**Sort the index table by retrieval_strength descending.** This ensures the most relevant topics surface first when Claude scans the index.

## Desirable Difficulty Bonus

When a topic file's `Last Modified` is **>14 days old** at the time of access:
- Grant **+2** to effective access count for SS calculation
- This models the FSRS finding that retrieving difficult-to-access memories strengthens them more

Example: A file with 2 accesses (normally SS=MED) that hasn't been touched in 3 weeks gets accessed → effective accesses = 4 → SS=HIGH.

## Update Procedure (Session End)

1. List all topic files read or written during this session
2. For each file:
   - Increment `Accesses` by 1
   - Update `Last Modified` to today
   - Check desirable difficulty bonus (was it >14 days since last access?)
   - Recalculate SS using (actual accesses + any bonus)
3. Recalculate retrieval_strength for ALL topic files (recency changed for today's files)
4. Re-sort the index table by retrieval_strength descending
5. Write updated MEMORY.md
