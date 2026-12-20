# Updating the Skill

## Update the installed universal core

Check and update the skill using the skills CLI:

```bash
npx skills check
npx skills update design-intelligence
```

Use the same installation scope used originally. If your CLI version differs, check `npx skills --help` and the current CLI documentation.

## Expected project-local installation paths

The universal core is installed separately from the native shortcut wrappers. For project-local installs, the expected locations are:

- Claude Code: `.claude/skills/design-intelligence/`
- Codex: `.agents/skills/design-intelligence/`
- Gemini CLI: `.agents/skills/design-intelligence/` (also supported natively at `.gemini/skills/design-intelligence/`)

The exact location may differ for global installs or if the CLI changes its agent-specific layout. Always confirm the actual installed directory. Do not assume a project-root `./design-intelligence/` folder exists.

## Update separately copied wrappers

The native wrapper source files are in repository-root `integrations/`. If you copied them into agent configuration folders, recopy the matching files after updating the package:

- Claude Code: `integrations/claude/commands/` to `.claude/commands/`
- Gemini CLI: `integrations/gemini/commands/` to `.gemini/commands/`
- Codex: `integrations/codex/skills/` to `.agents/skills/`

Wrappers refer to the installed universal package at the expected paths documented in each integration guide. If your install path differs, update the paths in the copied wrappers.

## Manual installation

Copy the complete `design-intelligence/` folder into the agent's supported skill directory. Keep `SKILL.md`, `commands/`, `references/`, `assets/`, `adapters/`, and `LICENSE` together. Manual copies do not update automatically.

## Safe update procedure

1. Back up locally modified files.
2. Review [CHANGELOG.md](CHANGELOG.md).
3. Update the universal package.
4. Recopy separately installed wrappers.
5. Run available checks and test the agent integrations you use.
6. Mark any unrun compatibility check NOT VERIFIED.

Do not silently overwrite locally modified skill files. No background update is provided by this repository.
