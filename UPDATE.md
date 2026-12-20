# Updating the Skill

This guide covers updating an existing installation. For a first-time install, start with the Quick Start in the root [README](README.md).

## Update the universal core

Use the skills CLI to check for and apply available updates:

```bash
npx skills check
npx skills update
```

CLI command behavior can vary by installed version. If a command is unavailable, check `npx skills --help` and the current skills CLI documentation. The commands above are documented guidance, not a claim that an update was run or verified in this repository.

## Update native shortcut wrappers

Wrappers are distributed separately from the universal core. If you copied native wrappers into an agent configuration folder, update them from the matching source directory under repository-root `integrations/`.

Use the relevant integration guide for exact source and destination paths:

- [Claude Code](integrations/claude/guide.md)
- [Gemini CLI](integrations/gemini/guide.md)
- [Codex](integrations/codex/guide.md)
- [Manual integration](integrations/manual.md)

Do not assume that every agent uses the same installation path. Confirm the actual installed location before changing wrapper paths.

## Safe update procedure

1. Back up locally modified files.
2. Review [CHANGELOG.md](CHANGELOG.md).
3. Update the universal core using the method supported by your installed CLI.
4. Update separately copied wrappers using the matching integration guide.
5. Run available checks and test the agent integrations you use.
6. Mark any unrun compatibility check NOT VERIFIED.

Do not silently overwrite locally modified skill files. This repository does not provide background updates.
