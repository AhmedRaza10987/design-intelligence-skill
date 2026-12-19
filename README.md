# Universal Design Intelligence Skill

A reusable design and UX workflow for AI agents and product teams. Audit existing experiences, plan improvements, build consistent design systems, and verify results across projects, platforms, and technology stacks.

**Project-neutral. Agent-neutral. Evidence-driven.**

## What it helps with
- Understand the business, users, roles, and real workflows.
- Audit an existing design system before changing it.
- Create design tokens, reusable components, and page patterns when needed.
- Improve navigation, task flows, accessibility, and responsive behavior.
- Design meaningful component states, feedback, and recovery paths.
- Consider performance on low-end devices and slow networks.
- Verify pages and complete workflows using evidence.

## Required workflow
**AUDIT → PLAN → APPROVAL → IMPLEMENT → VERIFY**

The agent inspects first, presents a plan, and waits for explicit approval before changing files. It then implements the approved scope and reports evidence, test results, and anything that remains NOT VERIFIED.

## Quick start

Install with the skills CLI:

```bash
npx skills add https://github.com/AhmedRaza10987/ui-ux-design-intelligence-skill/tree/main/design-intelligence
```

To preview the available skill before installing, add `--list` to the command.

You can also install manually by copying the complete design-intelligence/ folder into a location your agent supports. Follow the matching guide in design-intelligence/integrations/.

Installation does not guarantee that every agent automatically activates the skill. Use the agent's supported skill-loading method.

## Updates

See the [Update Guide](UPDATE.md) for CLI updates, manual updates, and separately copied agent shortcut wrappers. The standard CLI supports checking and manually running updates; it does not silently update every user's device in the background.

## Shortcuts

The package includes six task shortcuts: `design-audit`, `design-plan`, `design-system`, `design-page`, `design-review`, and `design-verify`. The portable definitions live in `design-intelligence/commands/`.

Native invocation differs by agent:
- Claude Code: install the command files into `.claude/commands/`, then use `/design-audit`, `/design-plan`, and the other matching names.
- Gemini CLI: install the TOML files into `.gemini/commands/`, then use the matching `/design-audit` style command.
- Codex: install the shortcut skill folders into `.agents/skills/`, then invoke them as `$design-audit`, `$design-plan`, etc., or select them through `/skills`. These are skill invocations, not custom slash commands.

See the agent-specific guides in `design-intelligence/integrations/`. These command wrappers are documented but remain NOT VERIFIED until tested with named agent versions.

## Package structure
| Path | Purpose |
|---|---|
| SKILL.md | Universal rules and workflow |
| commands/ | Portable task shortcut definitions |
| references/ | Focused guidance loaded only when relevant |
| integrations/ | Setup guidance and native shortcut wrappers for supported agents |
| adapters/ | Optional project-specific rules, separate from the universal core |
| README.md | Full package documentation |
| CHANGELOG.md | Change history |
| LICENSE | Project license |

## Documentation
- [Full package guide](design-intelligence/README.md)
- [Core skill instructions](design-intelligence/SKILL.md)
- [Task shortcuts](design-intelligence/commands/)
- [Reference library](design-intelligence/references/)
- [Agent integrations](design-intelligence/integrations/)
- [Project adapter guide](design-intelligence/adapters/README.md)
- [Changelog](design-intelligence/CHANGELOG.md)

## Compatibility and verification
Integration guides explain how to provide the skill to each agent. They do not claim automatic discovery or compatibility. An integration should be marked tested only after it has been run with a named agent version and its result recorded.

## License
Licensed under the MIT License. See [LICENSE](design-intelligence/LICENSE) for the full terms.

## Contributing
Explain the problem and intended scope before proposing changes. Keep the universal core reusable: project-specific architecture, branding, security, and technology rules belong in optional adapters, not universal references. Never claim a test passed unless it was actually run.
