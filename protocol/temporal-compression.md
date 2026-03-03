# Phase 3: Logarithmic Temporal Compression

> Human memory follows power-law decay, not a binary cutoff.
> Recent events get full detail; older events get progressively compressed, never deleted entirely.
> Critical/High events resist decay — surprise-weighted encoding creates stronger memory traces.

## When to Run

At the **beginning of each day** (first session of the day): compress the activity stream in CLAUDE.md.

## Decay Schedule

| Time Horizon | Granularity | What to Keep |
|-------------|-------------|--------------|
| **Today** | Each entry as individual record with full context | Everything |
| **Yesterday** | Each entry compressed to one summary line | All entries, compressed |
| **This week** (2-7 days) | Aggregated per project, one line per project | Project summaries |
| **This month** (8-30 days) | Only `[!CRIT]` and `[!HIGH]` events | Severe events only |
| **Older** (30+ days) | Move to `activity-log-archive.md`, compress by month | Monthly summaries |

## Compression Example

The **same event** at each compression level:

**Today** (full context):
```
- 03-15 | TaskFlow | Fixed auth token refresh: cached JWT used expired token because
  middleware stored it for 24h instead of checking exp claim. Root cause: copied from
  tutorial assuming short sessions. | completed | [!HIGH]
```

**Yesterday** (summary line):
```
- 03-15 | TaskFlow | Fixed auth token refresh (cached JWT expiry) | completed | [!HIGH]
```

**This week** (per-project aggregate):
```
- 03-15 | TaskFlow | Auth fix + 2 API endpoints + dashboard redesign | completed
```

**This month** (CRIT/HIGH only):
```
- 03-15 | TaskFlow | [!HIGH] Auth token caching bug fixed | completed
```

**Archive** (monthly summary in `activity-log-archive.md`):
```
## 2026-03
### TaskFlow | Auth system overhaul, 12 API endpoints, dashboard v2
- [!HIGH] JWT caching bug in auth middleware
```

## Activity Stream Format in CLAUDE.md

```markdown
## Activity Stream (Logarithmic Temporal Compression)

### Today (MM-DD)
<!-- Individual entries with full context -->

### Yesterday (MM-DD)
<!-- Summary lines -->

### This Week (MM-DD ~ MM-DD)
<!-- Per-project aggregates -->

### This Month Earlier ([!CRIT/HIGH] only)
<!-- Severe events only -->

> Older entries --> memory/activity-log-archive.md
```

## TCM Contiguity Linking

When an event is causally connected to a prior event, append `[<--follows event-description]`:

```
- 03-16 | DataPipe | [!CRIT] Found duplicate rows in ETL output | completed
  [<--follows 03-15 schema migration]
```

This creates temporal context chains. When Claude encounters a `<--follows` link, it can reconstruct the causal reasoning that led from one event to the next.

**Contiguity links survive compression.** When compressing, preserve the `<--follows` marker even in summary form.
