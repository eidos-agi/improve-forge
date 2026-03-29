# improve-forge Rubric

Score each dimension 1-10. Every score must cite specific evidence.

| Dimension | What It Measures | 1 (broken) | 5 (works but rough) | 10 (nothing to improve) |
|-----------|-----------------|------------|---------------------|------------------------|
| Reliability | Does it work with real inputs? | Crashes on basic use | Works on happy path, untested edges | Battle-tested, comprehensive tests pass |
| Performance | Is it fast enough? Resource-efficient? | Unusable slowness or resource leak | Acceptable but unoptimized | Profiled, optimized, within budgets |
| UX | Would a human understand it in 30 seconds? | Confusing, no onboarding | Functional but rough | Intuitive, delightful, self-explanatory |
| Security | Would you run it on a machine with secrets? | Obvious vulnerabilities | No glaring issues, not audited | Audited, hardened, follows OWASP |
| Code Quality | Can the next developer read and modify it? | Spaghetti, no structure | Readable but inconsistent | Clean, idiomatic, well-structured |
| Documentation | Can someone use it without reading the code? | No docs | README exists, incomplete | Complete docs, examples, API reference |
| Packaging | Can someone install it without your help? | Manual setup only | Build works, rough edges | One command install, signed, tested |
| Vision Alignment | Does the code match the stated purpose? | Code contradicts vision | Mostly aligned, gaps | Perfect match, every feature serves the vision |
| Production Readiness | Would you ship this to a stranger? | Prototype only | Works for author, fragile for others | Ship-ready, handles errors, tested on fresh machine |
| **Contracts** | Are data boundaries defined as schemas? | No contracts, implicit formats | Some contracts, some implicit | Every data output has a JSON Schema in contracts/ |

## Scoring Rules

- Every score MUST cite a specific file, function, or behavior
- Score relative to the project's own vision, not a universal standard
- A 10 is rare — almost everything can improve
- A 1 means actively broken, not merely absent
- N/A is valid for dimensions that don't apply (e.g., performance for a docs-only repo)

## Contract Scoring Guide

Contracts define data boundaries — the schemas that make a project's outputs machine-readable and validatable. Score the contracts dimension by checking:

- Does `contracts/` directory exist?
- For each structured data output (JSON files, API responses, stored records), is there a corresponding `.schema.json`?
- Are existing contracts complete (all required fields, types, descriptions)?
- Can output actually be validated against the schema?
- Are contracts referenced by skills/code, or are they orphaned?

| Score | Meaning |
|-------|---------|
| 1 | No contracts. Data formats are implicit, buried in code or prose. |
| 3 | Some contracts exist but incomplete or not referenced. |
| 5 | Key outputs have contracts. Some gaps. |
| 7 | All major outputs have contracts. Referenced by skills. |
| 9 | Complete contracts with validation. Schemas are the source of truth. |
| 10 | Every data boundary has a schema. Output is validated at write time. |
