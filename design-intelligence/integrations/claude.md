# Claude Code Integration

**EXPERIMENTAL — NOT VERIFIED**

This guide describes the intended setup. The core skill can be provided as project files, but the shortcut wrappers have not yet been tested in a named Claude Code version. Do not treat this as a compatibility guarantee.

## Install the core skill

1. Keep the complete `design-intelligence/` directory in the project or another location Claude Code can read.
2. Keep `SKILL.md`, `commands/`, `references/`, `integrations/`, and `adapters/` together.
3. Use the skill or instruction mechanism supported by the installed Claude Code version. Follow its current official documentation for exact locations and configuration.

## Install shortcut commands

Copy the six Markdown files from `integrations/claude/commands/` into the project's `.claude/commands/` directory.

The intended commands are:

- `/design-audit`
- `/design-plan`
- `/design-system`
- `/design-page`
- `/design-review`
- `/design-verify`

Each command wrapper points to its portable definition in `commands/` and the universal `SKILL.md`. Keep the core package available at the documented path, or adjust the paths in the wrapper files to match your installation.

## Loading

1. Open or provide `SKILL.md` first.
2. Tell Claude which task is being performed.
3. Provide only the references listed for that task in `SKILL.md`.
4. Provide only relevant project adapter documents, if an adapter exists.
5. Ask Claude to identify missing files or unavailable tools before relying on them.

Do not assume that placing the folder in the repository automatically loads the core skill.

## Working rules

The skill's AUDIT → PLAN → APPROVAL → IMPLEMENT → VERIFY process applies. Claude must follow the user's and project's approval requirements before changing files.

## Missing references and unavailable capabilities

If a reference is missing, report it. Do not invent its contents. If Claude cannot inspect a running app, use a browser, access a device, or run tests, mark the relevant check NOT VERIFIED and explain why.

## Verification status

Shortcut wrappers are EXPERIMENTAL and NOT VERIFIED. Before calling this integration tested, record the exact Claude Code version, installation method, date, command invoked, files loaded, and actual result.
