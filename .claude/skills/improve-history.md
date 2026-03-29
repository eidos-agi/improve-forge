# improve-history — View Improvement History for a Project

Show how a project has improved over time. Surface the next priority.

## Trigger

User says `/improve-history` or asks about improvement history.

### Arguments

- `<path>` — optional. Path to the project. Defaults to cwd.

## Instructions

1. Read all files in `<path>/improvements/*.json`, sorted by filename (date order).

2. If no files exist: "No improvement history. Run `/improve` first."

3. Display the trend table:

```
## Improvement History: <project name>

| Date | Overall | Rel | Perf | UX | Sec | Quality | Docs | Pkg | Vision | Prod | Focus | Delta |
|------|---------|-----|------|----|-----|---------|------|-----|--------|------|-------|-------|
| 03-29 | 35/70 | 3 | - | 5 | - | 6 | 4 | 6 | 8 | 3 | packaging | +3 |
| 03-29-2 | 39/70 | 5 | - | 5 | - | 6 | 5 | 6 | 8 | 4 | prod-ready | +1 |
```

Use `-` for N/A dimensions. Delta column shows the change in the focused dimension.

4. Show overall trend: "Improved from 35 to 39 (+4) over 2 runs"

5. **Surface next priority** from the latest snapshot's `next_priority` field:
   ```
   Next priority: <next_priority from latest snapshot>
   ```
   If `next_priority` is missing, derive it from the lowest-scoring dimension.

6. Show the 3 lowest-scoring dimensions as remaining gaps.

7. If 3+ snapshots exist, note patterns: "Documentation improved every run" or "Reliability untouched since first run."

## Rules

- Read-only. Don't modify anything.
- Use N/A dimensions' denominator from the snapshot, not hardcoded /90.
