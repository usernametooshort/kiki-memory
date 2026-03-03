# Memory Palace — Temporal Retrieval Index

> Route map of the memory palace, sorted by **retrieval strength** (access_count * recency) descending.
> Architecture: Hippocampal Index (spatial) + TCM Temporal Context (temporal) + Bjork Dual Strength (SS/RS)

## Topic File Index (by retrieval strength descending)

| File | Content | Last Modified | Accesses | SS |
|------|---------|:------------:|:--------:|:--:|
| [taskflow.md](taskflow.md) | Todo app: React/Express/PostgreSQL/WebSocket | 03-20 | 8 | VERY HIGH |
| [datapipe.md](datapipe.md) | ETL: Python/Airflow/BigQuery/monitoring | 03-20 | 5 | HIGH |

> **Retrieval rule**: When working on a project, read its topic file. Files with SS=LOW that are re-accessed after a long gap receive a larger SS boost (FSRS desirable difficulty).

## Behavioral Disciplines [SS=VERY HIGH, always enforce]

### Time Verification [03-05 discovered, STABLE]
**When making time-dependent decisions --> run `date` command first.** Never mental-math dates.
- Lesson: Miscalculated day of week, deployed cron job on wrong schedule

### API Modification [03-08 discovered, STABLE]
**When changing an API --> read consumer code first.** Never guess field names from memory.
- Change backend --> grep frontend for field usage --> match names/types/formats
- Change frontend --> curl backend to confirm response shape
- After deploy --> verify frontend actually renders correctly, not just 200 OK

### Data Flow Integrity [03-12 discovered, STABLE]
**When a fix touches one point in a data flow --> check other points in the same flow.**
- Lesson: Fixed ETL transform but forgot to update the downstream aggregation query

## Cross-Project Trap List (Top 5) [by severity, with temporal provenance]

1. **[CRIT]** Source API pagination returns overlapping rows --> deduplicate all ETL output `[03-08 discovered, STABLE]` -->datapipe.md
2. **[CRIT]** SQL injection via string concatenation in search --> use parameterized queries `[03-05 discovered, STABLE]` -->taskflow.md
3. **[HIGH]** JWT cached for 24h ignoring exp claim --> check expiry on each request `[03-19 discovered, STABLE]` -->taskflow.md
4. **[HIGH]** BigQuery 50k row batch causes timeout --> use 10k batches with retry `[03-20 discovered, STABLE]` -->datapipe.md
5. **[MED]** Docker env file treats quoted values as literal strings `[03-02 discovered, STABLE]` -->taskflow.md

## Temporal Adjacency Graph (TCM Contiguity)

```
TaskFlow timeline:
  03-02 initial deploy --> 03-05 SQL injection fix --> 03-18 dashboard redesign
  --> 03-19 JWT caching bug --> 03-20 WebSocket support

DataPipe timeline:
  03-03 pipeline setup --> 03-07 schema migration v2 --> 03-08 duplicate rows discovered
  --> 03-16 schema v3 + monitoring --> 03-20 BigQuery timeout fix
```

## Quick Reference Tables

| Port | Service | Host | Status |
|------|---------|------|--------|
| 3000 | TaskFlow Frontend | prod-server | Running |
| 3001 | TaskFlow API | prod-server | Running |
| 8080 | Airflow UI | staging | Running |

## Active Blockers [with timestamps for age tracking]

- **WebSocket scaling**: Need to evaluate Redis adapter for multi-instance support `[since 03-20, 0 days]`
- **BigQuery cost optimization**: Daily scan costs rising, need partition pruning `[since 03-15, 5 days]`
