# Gemini CLI Integration

**EXPERIMENTAL — NOT VERIFIED**

## Install the universal core

Install the skill with the skills CLI for Gemini CLI:

```bash
npx skills add AhmedRaza10987/ui-ux-design-intelligence-skill --skill design-intelligence --agent gemini-cli
```

For a project-local install through the skills CLI, the expected path is:

```text
.agents/skills/design-intelligence/SKILL.md
```

Gemini CLI also supports the native workspace skill path `.gemini/skills/design-intelligence/`. The skills CLI may use its shared `.agents/skills/` location. Keep the complete package intact. If your CLI version or installation scope uses another directory, resolve the actual installed path. Do not assume `./design-intelligence/` exists at the project root.

## Install shortcut commands

Copy the six TOML files from `integrations/gemini/commands/` into `.gemini/commands/`. The wrappers first expect the skills CLI location `.agents/skills/design-intelligence/` and also recognize the native Gemini location `.gemini/skills/design-intelligence/`. If your installation uses another supported location, update the two file paths in each wrapper.

Commands: `/design-audit`, `/design-plan`, `/design-system`, `/design-page`, `/design-review`, and `/design-verify`.

## Loading and verification

Each wrapper reads the installed core `SKILL.md` and its matching portable command under `commands/`. If neither supported location contains the required files, stop and ask for the actual installed path. Do not assume Gemini can read local files without the required CLI capability or file access.

The core workflow and approval rules remain mandatory. These wrappers are EXPERIMENTAL and NOT VERIFIED until tested in a named Gemini CLI version. Record the version, install scope, command, files loaded, date, and result before claiming compatibility.
