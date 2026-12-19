# Updating the Skill

This guide explains how to keep the Universal Design Intelligence Skill current.

## Recommended: update with the skills CLI

First, check whether an installed skill has an update available:

```bash
npx skills check
```

Update this skill:

```bash
npx skills update design-intelligence
```

To update all skills managed by the CLI:

```bash
npx skills update
```

Use the same installation scope you used originally. If you installed the skill globally, use the CLI's global option when checking and updating. Run `npx skills --help` if your installed CLI version uses different options.

The skills CLI has its own Node.js compatibility requirements, which may change. If an install, check, or update command reports a runtime error, read the current CLI documentation and install a supported Node.js version before retrying. The direct GitHub skill-folder installation command shown in the READMEs follows the CLI's documented URL pattern, but this repository's live installation has not yet been confirmed.

## Manual installation

If you copied the folder yourself:

1. Keep a backup of your current `design-intelligence/` folder, especially if you changed any files locally.
2. Get the latest `design-intelligence/` folder from the repository's `main` branch.
3. Compare your local changes with the new version.
4. Replace or merge the files.
5. Keep project-specific rules in your own adapter. Do not put private project rules into the universal package.

Manual copies do not update automatically.

## Updating agent shortcut wrappers

The portable shortcut definitions in `design-intelligence/commands/` are the source of truth. The thin agent-specific wrappers live under `design-intelligence/integrations/` and point back to those portable definitions and the universal `SKILL.md`.

If you separately copied wrappers into an agent's own configuration folder, updating the main skill folder does not update those separate copies. After updating the package, copy the latest matching wrappers again:

- Claude Code: copy the six `.md` files into `.claude/commands/`.
- Gemini CLI: copy the six `.toml` files into `.gemini/commands/`.
- Codex: copy the six shortcut skill folders into `.agents/skills/`.

Keep the full package folder available because wrappers refer to the portable command definitions and core skill. Check the relevant integration guide for setup details. The native wrappers are experimental and NOT VERIFIED until tested in named agent versions.

## Can updates happen automatically?

The standard CLI provides explicit check and update commands. It does not guarantee a background update on every user's device.

You may schedule the CLI update command on your own computer, or use a trusted automation that checks for a new version and asks before replacing local files. This is optional and is not provided or controlled by this repository.

Do not silently overwrite locally modified skill files. Back up or compare local changes first. For production workflows, review the changelog and test the updated skill before relying on it.

## Version and release checks

Before adopting an update:

1. Review `design-intelligence/CHANGELOG.md`.
2. Check the repository's latest commits or release notes.
3. Review changes to `SKILL.md`, commands, and relevant references.
4. Test the agent integrations you actually use.
5. Report untested compatibility as NOT VERIFIED.

The skill's version is recorded in the frontmatter of `design-intelligence/SKILL.md`. A version should be increased when the maintainers prepare a release, not simply because a documentation commit was made.
