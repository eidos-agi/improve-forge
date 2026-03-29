---
title: "eidos-improve: Leave Every Project Better Than You Found It"
type: "vision"
date: "2026-03-29"
---

## North Star

eidos-improve is a forge that systematically improves any project. Point it at a codebase. It scores, prioritizes, fixes, verifies, and moves on. Like an employee who shows up, does the work, and leaves the project better than they found it.

## What It Does (priority order)

1. **Score** — Evaluate the project across a fixed rubric: reliability, performance, UX, security, code quality, documentation, packaging, vision alignment, production readiness
2. **Prioritize** — Find the highest-impact gap between what the project should be (visionlog) and what it actually is (code)
3. **Fix** — Make the improvement. Not a suggestion. The actual fix.
4. **Verify** — Prove the fix works. Run tests, re-score, measure the delta.
5. **Record** — Store the improvement snapshot so the next agent knows what was done.

## What It Is Not

- Not a linter. Linters check syntax. This checks whether the project helps a human.
- Not a code reviewer. Code reviews opine. This fixes.
- Not a monitoring tool. This doesn't watch. It acts.

## The Rubric

Every project is scored 1-10 on these dimensions:

| Dimension | What It Measures |
|-----------|-----------------|
| Reliability | Does it work? Has it been tested with real inputs? |
| Performance | Is it fast enough? Does it waste resources? |
| UX | Would a human understand it in 30 seconds? |
| Security | Would you run it on a machine with secrets? |
| Code Quality | Can the next developer read and modify it? |
| Documentation | Can someone use it without reading the code? |
| Packaging | Can someone install it without your help? |
| Vision Alignment | Does the code match the stated purpose? |
| Production Readiness | Would you ship this to a stranger? |

## The Output

Each improvement run produces a snapshot:
```
improvements/
  2026-03-29.json    # scores, fixes applied, delta from previous
  2026-04-05.json    # next run
```

Over time, you see the project getting better. The forge tracks its own impact.

## Success Metric

Any agent, pointed at any project, can invoke eidos-improve and leave the project measurably better — without knowing the project's history, without prior context, without asking questions.
