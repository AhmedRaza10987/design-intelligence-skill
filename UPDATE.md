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

The CLI requires a supported Node.js version. If the command reports a Node.js version error, upgrade Node.js to the version required by your installed skills CLI, then retry.

## Manual installation

If you copied the folder yourself:

1. Keep a backup of your current `design-intelligence/` folder, especially if you changed any files locally.
2. Get the latest `design-intelligence/` folder from the repository's `main` branch.
3. Compare your local changes with the new version.
4. Replace or merge the files.
5. Keep project-specific rules in your own adapter. Do not put private project rules into the universal package.

Manual copies do not update automatically.

## Updating agent shortcut wrappers

The portable shortcut definitions live in `design-intelligence/commands/`. The agent-specific wrappers live under `design-intelligence/integrations/`.

If you separately copied wrappers into an agent's own configuration folder, updating the main skill folder does not necessarily update those separate copies. Copy the latest matching wrappers again:

- Claude Code: `.md` files into `.claude/commands/`.
- Gemini CLI: `.toml` files into `.gemini/commands/`.
- Codex: shortcut skill folders into `.agents/skills/`.

Keep the full package folder available because wrappers refer to the portable command definitions and core skill. Check the relevant integration guide for setup details.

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
