# Codex Integration

**EXPERIMENTAL — NOT VERIFIED**

## Install the universal core

Install the skill with the skills CLI for Codex:

```bash
npx skills add AhmedRaza10987/ui-ux-design-intelligence-skill --skill design-intelligence --agent codex
```

For a project-local installation, the expected core path is:

```text
.agents/skills/design-intelligence/SKILL.md
```

Keep the complete package intact. If you use a global installation or another configured skill directory, resolve the actual installed path. Do not assume `./design-intelligence/` exists at the project root.

## Install shortcut skills

Copy each folder from `integrations/codex/skills/` into the project's `.agents/skills/` directory. The wrappers expect the universal core at `.agents/skills/design-intelligence/`. If the core is installed elsewhere, update the two referenced paths in each shortcut wrapper.

Invoke with `$design-audit`, `$design-plan`, `$design-system`, `$design-page`, `$design-review`, or `$design-verify`, or use the skill picker where available. These are skill invocations, not custom slash commands.

## Loading and verification

Each wrapper reads the installed core `SKILL.md` and its matching portable command under `commands/`. If either is missing, stop and ask for the actual installed path. Never assume a project-root `design-intelligence/` directory.

The core workflow and approval rules remain mandatory. These wrappers are EXPERIMENTAL and NOT VERIFIED until tested in a named Codex version. Record the version, install scope, command, files loaded, date, and result before claiming compatibility.
