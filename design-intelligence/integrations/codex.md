# Codex Integration

## Purpose

This guide explains how to provide the Universal Design Intelligence Skill to Codex. Exact discovery behavior depends on the Codex product, version, and configuration.

## Placement

1. Copy the complete `design-intelligence/` directory into the repository or another location Codex can access.
2. Keep the references and adapters beside `SKILL.md`.
3. Configure or reference the entry file using the supported instructions or skill mechanism for the installed Codex version.
4. Check current Codex documentation for the correct configuration and discovery behavior.

Do not assume that Codex automatically reads an arbitrary folder just because it is in the repository.

## Loading

1. Read or provide `SKILL.md` first.
2. Load only the references needed for the task.
3. Load only relevant adapter documents for the current project.
4. Confirm that the agent can actually read each required file.

If the skill is not automatically discovered, explicitly reference `SKILL.md` in the task or supported project instructions.

## Working rules

The skill's AUDIT → PLAN → APPROVAL → IMPLEMENT → VERIFY process applies. Codex must wait for explicit owner approval before changing files.

## Missing references and unavailable capabilities

Report missing files instead of guessing. If Codex cannot access the running app, target device, or test environment, mark those checks NOT VERIFIED.

## Verification status

Compatibility with Codex is NOT VERIFIED. To verify, record the exact Codex product/version, configuration, date, task used, files loaded, and actual result.
