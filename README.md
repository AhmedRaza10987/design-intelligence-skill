# Universal Design Intelligence Skill

A reusable, project-neutral design and UX workflow for AI agents and product teams.

**Project-neutral. Agent-neutral. Evidence-driven.**

## What it helps with

- Understand business goals, users, roles, and workflows.
- Audit and reuse existing design systems.
- Design reusable components, pages, navigation, and states.
- Improve accessibility, responsive behavior, and interaction quality.
- Consider performance, reliability, and recovery.
- Verify complete user workflows using evidence.

## Required workflow

**AUDIT → PLAN → APPROVAL → IMPLEMENT → VERIFY**

The agent inspects first, presents a plan, and waits for explicit approval before changing project files by default. See [the universal skill](design-intelligence/SKILL.md).

## Quick Start

Install the universal core with the skills CLI:

```bash
npx skills add AhmedRaza10987/ui-ux-design-intelligence-skill --skill design-intelligence
```

For platform-specific setup, manual installation, installation paths, and native shortcut wrappers, use the matching guide in [integrations/](integrations/). Those guides describe expected paths; live compatibility remains NOT VERIFIED until tested with named agent versions.

The installable `design-intelligence/` folder contains only the universal runtime skill: its entry file, portable commands, references, assets, adapters, and MIT license. Agent-specific wrappers and setup guides live in the repository-root `integrations/` folder and are not part of the universal skill installation.

## Portable shortcuts

The six portable command definitions live in `design-intelligence/commands/`:

- `design-audit`
- `design-plan`
- `design-system`
- `design-page`
- `design-review`
- `design-verify`

Native wrappers are maintained separately under `integrations/claude/`, `integrations/gemini/`, and `integrations/codex/`. See the relevant integration guide for setup and invocation details.

## Repository structure

| Path | Purpose |
|---|---|
| `design-intelligence/` | Standalone universal runtime skill |
| `design-intelligence/commands/` | Portable task definitions |
| `design-intelligence/references/` | Selectively loaded guidance |
| `design-intelligence/assets/` | Runtime templates and assets |
| `design-intelligence/adapters/` | Optional project-specific rules |
| `integrations/` | Agent-specific wrappers and setup guides |
| `examples/` | Illustrative walkthroughs; not runtime package content |
| `evals/` | Evaluation cases and evaluator instructions |
| `CHANGELOG.md` | Canonical change history |
| `UPDATE.md` | Update and maintenance guide |

## Documentation

- [Universal skill instructions](design-intelligence/SKILL.md)
- [Portable commands](design-intelligence/commands/)
- [References](design-intelligence/references/)
- [Project adapters](design-intelligence/adapters/README.md)
- [Project adapter starter template](design-intelligence/assets/project-adapter-template.md)
- [Illustrative Operate-mode dashboard walkthrough](examples/operate-dashboard-walkthrough.md)
- [Claude Code guide](integrations/claude/guide.md)
- [Gemini CLI guide](integrations/gemini/guide.md)
- [Codex guide](integrations/codex/guide.md)
- [Manual integration guide](integrations/manual.md)
- [Update guide](UPDATE.md)
- [Changelog](CHANGELOG.md)
- [Evaluation cases](evals/cases.json)
- [Evaluation method](evals/evaluator.md)

## Quality checks

GitHub Actions validates Markdown, skill frontmatter, JSON, TOML, and internal links. It also checks that the universal package contains exactly one `SKILL.md`, that the root and package MIT licenses are identical, and that all three native wrapper sets match the six portable commands and their documented install paths.

CI checks do not prove live compatibility with Claude Code, Gemini CLI, Codex, or the skills CLI. Those remain NOT VERIFIED until tested in named versions.

## License

MIT. The repository root and standalone package each include the license notice.
