# improve-contracts — Define and Validate Data Contracts

Find every data boundary in a project. For each one, either validate the existing contract or create one. Contracts are JSON Schema files in `contracts/` that define what the data looks like.

## Trigger

User says `/improve-contracts` or asks to define contracts, schemas, or data boundaries.

### Arguments

- `<path>` — optional. Path to the project. Defaults to cwd.

## Instructions

### Step 1: Find Data Boundaries

A data boundary is any place where the project writes structured data that something else reads. Look for:

- JSON files written to disk (improvement snapshots, learning logs, manifests)
- JSON files read from disk (config files, state files)
- API request/response payloads
- Database schemas
- Inter-process communication (Unix sockets, HTTP, stdin/stdout)
- File structures (directories with conventions like bucket-per-recording)
- YAML/TOML config files with expected structure

For each boundary found, note: what writes it, what reads it, what format it expects.

### Step 2: Check Existing Contracts

Look in `contracts/` for `.schema.json` files. For each data boundary from Step 1:
- **Has a contract:** Validate that real data conforms. Read an actual output file and check it against the schema.
- **No contract:** This is a gap. The format is implicit — buried in code, examples, or prose.

### Step 3: Extract or Create Contracts

For each boundary without a contract:

1. Find the most authoritative definition of the format (code that writes it, example in a skill file, real output file)
2. Write a JSON Schema for it in `contracts/<name>.schema.json`
3. Include: `$schema`, `$id`, `title`, `description`, `required`, all `properties` with types and descriptions
4. Add an example file: `contracts/<name>.example.json`

For each boundary with a contract that doesn't match reality:
1. Read real output data
2. Compare to schema
3. Fix whichever is wrong (the schema or the code)

### Step 4: Wire Contracts to Skills

If the project has skills that produce contracted data, update the skill to reference the contract:

```markdown
Write output conforming to `contracts/improvement-snapshot.schema.json`.
```

This is how skills become scaffolding — the contract is the truth, the skill is the guide.

### Step 5: Record

Add findings to the project's improvement snapshot:
- How many data boundaries found
- How many had contracts
- How many contracts created
- Contracts dimension score (before → after)

## Rules

- **The contract is the truth.** If real data disagrees with the schema, figure out which is wrong.
- **Every contract must have a real example.** Schema without example is untestable.
- **Contracts go in `contracts/`.** Not in skill files, not in README, not in code comments.
- **Use JSON Schema draft 2020-12.** Include `$schema` and `$id`.
- **Describe every field.** A schema without descriptions is a schema only machines can read.
