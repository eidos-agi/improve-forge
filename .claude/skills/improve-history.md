# improve-history — View Improvement History for a Project

Show how a project has improved over time.

## Trigger

User says `/improve-history` or asks about improvement history.

### Arguments

- `<path>` — optional. Path to the project. Defaults to cwd.

## Instructions

1. Read all files in `<path>/improvements/*.json`
2. Sort by date
3. Display as a table:

```
## Improvement History: <project name>

| Date | Overall | Reliability | Perf | UX | Security | Quality | Docs | Packaging | Vision | Prod | Focus | What Changed |
|------|---------|-------------|------|----|----------|---------|------|-----------|--------|------|-------|-------------|
| 03-29 | 36/90 | 3 | 4 | 4 | 3 | 5 | 2 | 4 | 9 | 2 | reliability | Fixed PTT re-entry |
| 04-05 | 42/90 | 5 | 4 | 5 | 3 | 5 | 4 | 4 | 9 | 3 | documentation | Added README |
```

4. Show the trend: "Overall improved from 36 to 42 (+6) over 2 runs"
5. Show remaining gaps: "Lowest dimensions: documentation (2), production readiness (2)"
6. Suggest what to improve next based on the pattern

## Rules

- If no `improvements/` directory exists, say so and suggest running `/improve` first
- Don't modify anything — this is read-only
