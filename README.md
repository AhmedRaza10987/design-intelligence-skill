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

## Package structure
| Path | Purpose |
|---|---|
| SKILL.md | Universal rules and workflow |
| references/ | Focused guidance loaded only when relevant |
| integrations/ | Setup guidance for Claude, Gemini, Codex, and other agents |
| adapters/ | Optional project-specific rules, separate from the universal core |
| README.md | Full package documentation |
| CHANGELOG.md | Change history |
| LICENSE | Project license |

## Documentation
- [Full package guide](design-intelligence/README.md)
- [Core skill instructions](design-intelligence/SKILL.md)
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
