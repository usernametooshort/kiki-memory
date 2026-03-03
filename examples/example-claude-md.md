# My Workspace

> **Architecture**: Bionic Temporal Memory System (kiki-memory)
> - **Spatial**: Method of Loci — this file = working memory, memory/ = long-term topic storage
> - **Temporal**: TCM — logarithmic time compression + power-law decay + dual strength dynamics
> - **Encoding**: Surprise-weighted — CRIT/HIGH events get richer encoding and longer retention

---

## Consolidation Protocol (CLS Dual System)

> Hippocampus (fast encoding) --> consolidation replay --> Neocortex (stable storage)

### Phase 1 — Encoding (During Session)
- Start task --> write activity stream entry `in-progress`
- Complete task --> update to `completed/failed`
- **Surprise markers**: Production incident/data loss = `[!CRIT]`, Architecture change/hard debug = `[!HIGH]`, Routine = no marker

### Phase 2 — Consolidation (Session End)
- Reusable knowledge --> extract to matching memory/ topic file (update `last_modified`)
- New trap --> evaluate for MEMORY.md Top Traps list
- Temporal adjacency: mark `[<--follows prior-event]` for causal links (TCM contiguity)

### Phase 3 — Decay (Logarithmic, Not Binary)
- **Today**: Each entry as individual record with context
- **Yesterday**: Each entry as summary line
- **This week (2-7d)**: Aggregated per project, one line each
- **This month (8-30d)**: Only `[!CRIT]` and `[!HIGH]` events
- **Older**: --> `memory/activity-log-archive.md` (compressed by month)

### Phase 4 — Strength Update (Bjork SS/RS)
- Topic files touched this session --> access_count++ (SS increases)
- Long-untouched file re-accessed --> SS gets larger boost (FSRS desirable difficulty)
- MEMORY.md topic index --> re-sort by retrieval strength (access_count * recency) descending

### Log Entry Format
```
- MM-DD | project-name | description | status | [!severity] [<--follows prior-event]
```

---

## Memory Palace Entrance --> memory/ Directory

- **taskflow.md** — Todo app: React + Express + PostgreSQL
- **datapipe.md** — ETL pipeline: Python + Airflow + BigQuery
- **MEMORY.md** — Retrieval index / behavioral disciplines / top traps / strength tracking

---

## Infrastructure Quick Reference

| Target | SSH | Docker Path |
|--------|-----|-------------|
| Production | `ssh prod-server` | docker (standard) |
| Staging | `ssh staging` | docker (standard) |

---

## Activity Stream (Logarithmic Temporal Compression)

### Today (03-20)
- 03-20 | TaskFlow | Adding WebSocket support for real-time task updates. Chose Socket.io over raw WS for reconnection handling. | in-progress
- 03-20 | DataPipe | Fixed BigQuery timeout: batch size was 50k rows, reduced to 10k with retry logic | completed | [!HIGH]

### Yesterday (03-19)
- 03-19 | TaskFlow | Auth token refresh bug fixed (JWT cached 24h instead of checking exp) | completed | [!HIGH]
- 03-19 | DataPipe | Added Slack alerting for pipeline failures | completed

### This Week (03-13 ~ 03-18)
- 03-18 | TaskFlow | Dashboard redesign + 3 new API endpoints + unit tests | completed
- 03-16 | DataPipe | Schema migration v3 + backfill script + monitoring setup | completed

### This Month Earlier ([!CRIT/HIGH] only)
- 03-08 | DataPipe | [!CRIT] Duplicate rows in ETL output — source API pagination bug | completed [<--follows 03-07 schema migration]
- 03-05 | TaskFlow | [!HIGH] SQL injection in search endpoint — switched to parameterized queries | completed

> Older --> `memory/activity-log-archive.md`
