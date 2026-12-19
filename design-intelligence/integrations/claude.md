# Claude Code Integration

## Placement

Place the `design-intelligence/` folder where Claude Code can read it. Common locations:

- Project root as `design-intelligence/`.
- A shared skills directory referenced by the project.

## Discovery

Claude Code does not automatically load this skill unless configured to do so. Record the actual loading method used.

## Loading

1. Read SKILL.md first.
2. Load only the references needed for the task.
3. Load an adapter only when working on that project.

## Handling missing references

If a reference file is missing, report it. Do not invent its contents.

## Reporting unavailable capabilities

If Claude Code cannot perform a check (no browser, no network tools), mark it NOT VERIFIED and explain why.

## Verification status

Compatibility with Claude Code is NOT VERIFIED. Record version, installation method, test date, and result when tested.