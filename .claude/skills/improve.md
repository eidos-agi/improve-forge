# improve — Systematically Improve a Project

Point this at any project. It scores, prioritizes, fixes, verifies, and leaves the project better than it found it.

## Trigger

User says `/improve` or asks to improve a project.

### Arguments

- `<path>` — optional. Path to the project. Defaults to current working directory.
- `--score-only` — optional. Just score, don't fix.
- `--focus <dimension>` — optional. Focus on one dimension (reliability, performance, ux, security, code-quality, documentation, packaging, vision-alignment, production-readiness).

## Instructions

### Step 0: Check Previous Runs

Look for `improvements/` directory in the project. If it exists, read the most recent snapshot JSON. Note:
- What was improved last time
- What was flagged as `next_priority`
- The previous scores (to compare against)

If this is the first run, proceed. If not, consider the `next_priority` from the last run — it may still be the right focus unless something more urgent has appeared.

### Step 1: Understand the Project

Read these files (skip any that don't exist):
1. `CLAUDE.md` — project instructions and constraints
2. `.visionlog/vision.md` — the stated purpose
3. `README.md` — what the user was told
4. `.visionlog/guardrails/` — what must not be violated

Then **detect the project type**:

| Type | How to detect | Implications |
|------|--------------|-------------|
| **Knowledge forge** | Has `.claude/skills/`, no `pyproject.toml`/`Package.swift`/`package.json` | Skip: performance, security. No builds or tests to run. Focus on: skill quality, documentation, packaging, vision alignment, production readiness (do the skills actually work?). |
| **Software project** | Has build system, source code, possibly tests | All dimensions apply. Run tests and builds in Step 6. |
| **Mixed** | Has both skills and software (e.g., MCP server forge) | All dimensions apply. |

This gives you the **should-be** (what the project is supposed to do) and the **project type** (which dimensions apply).

### Step 2: Understand What Actually Exists

1. Read the directory structure
2. Read key source files (entry points, main modules, skills)
3. **Check for contracts** — does `contracts/` exist? Are there JSON Schema files defining the project's data boundaries? If yes, these are the definition of "correct." If no, note which data outputs have no contract (that's a finding).
4. For software: check tests, build system, dependencies
5. For software: check for built-in logging/instrumentation (chain logs, debug views) — if absent, that's a reliability gap
6. For software: check `.gitignore` exists and build artifacts aren't tracked
7. For multi-language apps (Swift+Python, JS+Rust): specifically check the language boundaries — that's where bugs hide
8. For forges: check skill completeness, template quality, guardrail coverage
9. For forges: check that data outputs (reports, snapshots, logs) have contracts in `contracts/`
10. Check git log — recent activity, state of development
11. Check for dead code, stale files, orphaned configs

This gives you the **is** — what the project actually does.

### Step 3: Score

Read the rubric at `templates/rubric.md` (in the improve-forge repo, wherever it's cloned). It defines all 9 dimensions with calibration examples.

Rate each applicable dimension 1-10 with specific evidence:

```
## Improvement Score: <project name>
Type: <knowledge forge | software | mixed>
Previous run: <date and overall score, or "first run">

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

**Overall: X/<applicable dimensions * 10>**
**Biggest Gap:** <dimension with most room for improvement>
```

Mark inapplicable dimensions as N/A. Adjust denominator.

### Step 4: Prioritize

Pick the **single highest-impact improvement**. Consider:
- The `next_priority` from the previous run (if it still applies)
- The dimension with the lowest score
- What would most improve the experience for the next person (human or agent) who encounters this project

State it: "The highest-impact improvement is: ___"

If `--score-only` was passed, stop here.

### Step 5: Fix

Make the improvement. Actually change files. Not a suggestion.

Rules:
- Read before you write
- For software: run tests after fixing. If they break, fix or revert.
- For forges: verify the skill you changed still reads coherently
- One fix per run. Depth over breadth.
- Don't violate the project's guardrails.

### Step 6: Verify

For software: run tests, run build, confirm passing. If possible, test with real input (not synthetic). The first real user test finds bugs that all synthetic tests miss — eidos-assistant passed 10 CI tests but failed on the first real microphone recording because synthetic tests ran from Terminal (which has PATH) while the .app didn't.
For knowledge forges: re-read the changed skill/doc. Does it still make sense? Does it connect to other skills properly? (This is where brutal-forge had a broken pipeline — brutalize didn't save reports, so shame-board couldn't find them.)

Re-score the dimension you fixed. Show the delta.

### Step 7: Record (MANDATORY)

This step is not optional. Every run must leave a record.

Write the improvement snapshot to `improvements/` in the project. Schema:

```json
{
  "date": "YYYY-MM-DD",
  "project": "<name>",
  "scores": { ... },
  "overall": N,
  "applicable_dimensions": N,
  "focus": "<dimension>",
  "improvement": "<what was fixed>",
  "files_changed": [],
  "delta": { "<dimension>": { "before": N, "after": N } },
  "next_priority": "<what to fix next and why>",
  "agent": "improve-forge"
}
```

Create `improvements/` if it doesn't exist. Filename: `YYYY-MM-DD.json`. Multiple runs on same day: append `-2`, `-3`.

### Step 8: Summary

One paragraph:
- What the project is
- What was the biggest gap
- What you fixed
- The delta
- What should be fixed next

## Rules

- **Check previous runs first.** Don't duplicate work. Build on what was done.
- **Detect project type.** A knowledge forge and a web app need different evaluation.
- **Always score before fixing.** The score determines the priority.
- **One fix per run.** Depth over breadth.
- **Never violate guardrails.** Read the project's guardrails first.
- **Always record.** Step 7 is mandatory. The next agent depends on it.
- **Be honest.** A generous score helps nobody.
- **Verify skill pipelines.** For forges, check that skills connect — one skill's output is another's input. Broken pipelines are production readiness bugs.
