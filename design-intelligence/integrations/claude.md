# Claude Code Integration

## Purpose

This guide explains how to make the Universal Design Intelligence Skill available to Claude Code. It does not guarantee automatic discovery or compatibility with every Claude Code version.

## Placement

1. Copy the complete `design-intelligence/` directory into the project or a shared location Claude Code can read.
2. Keep `SKILL.md`, `references/`, `integrations/`, and `adapters/` together so relative paths remain valid.
3. Use the skill or instruction mechanism supported by the installed Claude Code version. Follow its current official documentation for the exact location and configuration format.

## Loading

1. Open or provide `SKILL.md` first.
2. Tell Claude which task is being performed.
3. Provide only the references listed for that task in `SKILL.md`.
4. Provide only the relevant project adapter documents, if an adapter exists.
5. Ask Claude to identify missing files or unavailable tools before relying on them.

Do not assume that placing the folder in the repository automatically loads it. If no supported automatic mechanism is configured, explicitly reference the entry file in the task or project instructions.

## Working rules

The skill's AUDIT → PLAN → APPROVAL → IMPLEMENT → VERIFY process applies. Claude must wait for explicit owner approval before changing files.

## Missing references and unavailable capabilities

If a reference is missing, report it. Do not invent its contents. If Claude cannot inspect a running app, use a browser, access a device, or run tests, mark the relevant check NOT VERIFIED and explain why.

## Verification status

Compatibility with Claude Code is NOT VERIFIED. To verify, record the Claude Code version, installation method, date, task used, files loaded, and actual result.
