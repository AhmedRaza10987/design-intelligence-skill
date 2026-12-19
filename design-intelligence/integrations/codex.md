# Codex Integration

## Placement

Add the `design-intelligence/` folder to the repository or to the agent's context path.

## Discovery

Codex may load files from the repository. Ensure SKILL.md is referenced in the task or in project instructions.

## Loading

1. Read SKILL.md.
2. Load references on demand based on the task.
3. Load adapters only for their projects.

## Handling missing references

Report missing files. Do not guess their contents.

## Reporting unavailable capabilities

If Codex cannot access the running app or tests, mark those checks NOT VERIFIED.

## Verification status

Compatibility with Codex is NOT VERIFIED. Record version, method, test date, and result when tested.