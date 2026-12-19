# Codex Integration

**EXPERIMENTAL — NOT VERIFIED**

This guide describes the intended setup for Codex. Exact discovery behavior depends on the Codex product, version, and configuration. The shortcut skill wrappers have not yet been tested in a named Codex version and are not a compatibility guarantee.

## Install the core skill

1. Keep the complete `design-intelligence/` directory in the repository or another location Codex can access.
2. Keep the references and adapters beside `SKILL.md`.
3. Configure or reference the entry file using the supported instructions or skill mechanism for the installed Codex version.
4. Check current Codex documentation for the correct configuration and discovery behavior.

Do not assume that Codex automatically reads an arbitrary folder just because it is in the repository.

## Install shortcut skills

Copy each of the six folders under `integrations/codex/skills/` into the project's `.agents/skills/` directory. Each folder contains its own `SKILL.md` wrapper.

Invoke a shortcut using the Codex skill name, for example:

- `$design-audit`
- `$design-plan`
- `$design-system`
- `$design-page`
- `$design-review`
- `$design-verify`

You can also use Codex's skill picker if it is available in your version. These are Codex skill invocations, not custom slash commands. The wrappers point to the portable definitions in `commands/` and the universal `SKILL.md`; keep the full core package accessible or adjust the paths to your installation.

## Loading

1. Read or provide `SKILL.md` first.
2. Load only the references needed for the task.
3. Load only relevant adapter documents for the current project.
4. Confirm that the agent can actually read each required file.

If the skill is not automatically discovered, explicitly reference `SKILL.md` in the task or supported project instructions.

## Working rules

The skill's AUDIT → PLAN → APPROVAL → IMPLEMENT → VERIFY process applies. Codex must follow the user's and project's approval requirements before changing files.

## Missing references and unavailable capabilities

Report missing files instead of guessing. If Codex cannot access the running app, target device, or test environment, mark those checks NOT VERIFIED.

## Verification status

Shortcut wrappers are EXPERIMENTAL and NOT VERIFIED. Before calling this integration tested, record the exact Codex product/version, configuration, date, shortcut invoked, files loaded, and actual result.
