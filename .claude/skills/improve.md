# improve — Systematically Improve a Project

Point this at any project. It scores, prioritizes, fixes, verifies, and leaves the project better than it found it.

## Trigger

User says `/improve` or asks to improve a project.

### Arguments

- `<path>` — optional. Path to the project. Defaults to current working directory.
- `--score-only` — optional. Just score, don't fix.
- `--focus <dimension>` — optional. Focus on one dimension (reliability, performance, ux, security, code-quality, documentation, packaging, vision-alignment, production-readiness).

## Instructions

### Step 1: Understand What This Project Should Be

1. Read `CLAUDE.md` if it exists — project instructions and constraints
2. Read `.visionlog/vision.md` if it exists — the stated purpose
3. Read `README.md` if it exists — what the user was told
4. Read `.visionlog/guardrails/` if they exist — what must not be violated
5. If none of these exist, read the top-level source files and infer purpose

This gives you the **should-be** — what the project is supposed to do.

### Step 2: Understand What This Project Actually Is

1. Read the directory structure (`ls`, `find`)
2. Read key source files (entry points, main modules)
3. Check for tests — do they exist? Do they pass?
4. Check for build system — does it build? Any errors?
5. Check git history — recent activity, open branches
6. Check for dead code, stale files, orphaned configs

This gives you the **is** — what the project actually does.

### Step 3: Score

Read the rubric at `templates/rubric.md` in the improve-forge repo (or `~/repos-eidos-agi/improve-forge/templates/rubric.md`). It defines all 9 dimensions with calibration examples for 1, 5, and 10.

Rate each dimension 1-10 with specific evidence. Output format:

```
## Improvement Score: <project name>

| Dimension | Score | Evidence |
|-----------|-------|----------|
| Reliability | X/10 | <specific file/function/behavior> |
| Performance | X/10 | <specific file/function/behavior> |
| UX | X/10 | <specific file/function/behavior> |
| Security | X/10 | <specific file/function/behavior> |
| Code Quality | X/10 | <specific file/function/behavior> |
| Documentation | X/10 | <specific file/function/behavior> |
| Packaging | X/10 | <specific file/function/behavior> |
| Vision Alignment | X/10 | <specific file/function/behavior> |
| Production Readiness | X/10 | <specific file/function/behavior> |

**Overall: X/90**
**Biggest Gap:** <the dimension with the most room for improvement>
```

Use N/A for dimensions that don't apply (e.g., performance for a docs-only repo). Adjust overall denominator accordingly.

### Step 4: Prioritize

Pick the **single highest-impact improvement**. The one that:
- Fixes the biggest gap between should-be and is
- Affects the most users (or the user the most)
- Is achievable in this session

State it clearly: "The highest-impact improvement is: ___"

If `--score-only` was passed, stop here. Output the score and the priority.

### Step 5: Fix

Make the improvement. Actually change the code/files/docs. Not a suggestion — the fix.

Rules:
- Read before you write. Understand the existing code.
- Run tests after fixing. If tests break, fix the tests or revert.
- Don't introduce new problems. A fix that breaks something else is not a fix.
- Keep the fix focused. One improvement per run. Don't scope-creep.

### Step 6: Verify

1. If tests exist, run them. All must pass.
2. If a build system exists, build. Must succeed.
3. Re-score the dimension you fixed. Show the delta.

### Step 7: Record

Write the improvement snapshot to `improvements/` in the project. Use the template at `templates/snapshot.json` in the improve-forge repo as the schema. Fill in all `{{VARIABLE}}` fields.

Create `improvements/` directory if it doesn't exist. Filename is `YYYY-MM-DD.json`. If multiple runs on the same day, append `-2`, `-3`, etc.

### Step 8: Summary

Output a one-paragraph summary:
- What the project is
- What was the biggest gap
- What you fixed
- What the delta was
- What should be fixed next

## Rules

- **Always read before writing.** Understand the project before changing it.
- **Always score before fixing.** The score determines the priority.
- **One fix per run.** Depth over breadth. Do one thing well.
- **Never violate guardrails.** Read the project's visionlog guardrails first.
- **Record every run.** The next agent needs to know what was done.
- **Be honest.** A generous score helps nobody. If it's broken, say so.
