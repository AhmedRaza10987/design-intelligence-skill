# Gemini Integration

**EXPERIMENTAL — NOT VERIFIED**

This guide describes the intended setup for Gemini CLI. Exact file and context capabilities depend on the Gemini product and tools being used. The shortcut wrappers have not yet been tested in a named Gemini CLI version and are not a compatibility guarantee.

## Provide the core skill

1. Keep the complete `design-intelligence/` directory together in a location your Gemini workflow can access.
2. Provide `SKILL.md` as the entry point.
3. Make the required `references/`, `commands/`, and relevant adapter files available as project files or through the connected development tool.
4. Check the current Gemini product documentation for supported project instructions, file limits, and context behavior.

Do not assume Gemini can discover local folders or read files from your computer without an enabled tool or explicit upload.

## Install shortcut commands (Gemini CLI)

Copy the six TOML files from `integrations/gemini/commands/` into the project's `.gemini/commands/` directory.

The intended commands are:

- `/design-audit`
- `/design-plan`
- `/design-system`
- `/design-page`
- `/design-review`
- `/design-verify`

Each TOML wrapper points to its portable definition in `commands/` and the universal `SKILL.md`. Keep the core package available at the documented path, or adjust the paths in the wrapper files to match your installation.

These instructions apply to Gemini CLI custom commands. Do not assume the same command mechanism exists in every Gemini app or product.

## Loading

1. Start with `SKILL.md`.
2. Provide only the references needed for the task.
3. Provide only adapter documents relevant to the current project.
4. Ask Gemini to identify missing files and unavailable capabilities before relying on them.

## Working rules

The skill's AUDIT → PLAN → APPROVAL → IMPLEMENT → VERIFY process applies. Gemini must follow the user's and project's approval requirements before changing files.

## Missing references and unavailable capabilities

If a reference cannot be attached or read, report the gap. Do not assume its contents. If the workflow cannot run tests or inspect the app, mark those checks NOT VERIFIED.

## Verification status

Shortcut wrappers are EXPERIMENTAL and NOT VERIFIED. Before calling this integration tested, record the exact Gemini CLI version, tooling, file-provisioning method, date, command invoked, and actual result.
