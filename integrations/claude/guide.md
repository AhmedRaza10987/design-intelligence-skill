# Claude Code Integration

**EXPERIMENTAL — NOT VERIFIED**

## Install the universal core

Install the skill with the skills CLI for Claude Code:

```bash
npx skills add AhmedRaza10987/ui-ux-design-intelligence-skill --skill design-intelligence --agent claude-code
```

For a project-local installation, the expected core path is:

```text
.claude/skills/design-intelligence/SKILL.md
```

The core package must remain intact, including `commands/`, `references/`, `assets/`, and `adapters/`. If you selected a global installation or a different agent scope, use the actual installed skill directory instead. Do not assume `./design-intelligence/` exists at the project root.

## Install shortcut commands

Copy the six files from `integrations/claude/commands/` into `.claude/commands/`. The wrappers expect the core at `.claude/skills/design-intelligence/`. If your installation uses another supported location, update the wrapper's two file paths to that exact location.

Commands: `/design-audit`, `/design-plan`, `/design-system`, `/design-page`, `/design-review`, and `/design-verify`.

## Loading and verification

The wrapper reads the installed core `SKILL.md` and its matching portable command under `commands/`. Provide only task-relevant references. If either file cannot be found, stop and ask for the correct installation path; never fall back to an assumed project-root folder.

The core workflow and approval rules remain mandatory. These wrappers are EXPERIMENTAL and NOT VERIFIED until tested in a named Claude Code version. Record the version, install scope, command, files loaded, date, and result before claiming compatibility.
