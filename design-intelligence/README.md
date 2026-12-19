# Universal Design Intelligence Skill

A reusable skill that helps AI agents and teams understand, design, audit, and improve software experiences. It is evidence-driven, business-aware, and designed to work across different products, languages, frameworks, platforms, and agents.

The universal core defines the process. Optional adapters hold rules for a particular project.

## Who can use it
- AI coding agents.
- Product designers and engineers working with AI agents.
- Teams that want a consistent design and verification process.

## What it covers
- Business and user discovery.
- Design system discovery and creation.
- Reusable components and component states.
- Page layouts, navigation, and workflow efficiency.
- UX principles and accessibility.
- Responsive behavior and interface writing.
- Motion and interaction feedback.
- Performance on constrained devices and networks.
- Reliability, recovery, audit, and verification.

## How it works
1. Provide the agent with SKILL.md.
2. Follow AUDIT → PLAN → APPROVAL → IMPLEMENT → VERIFY.
3. Load only the references needed for the current task.
4. Load a project adapter only when one exists and applies.
5. Record evidence, test results, and anything not verified.

The core is the shared source of truth. Do not duplicate its instructions inside agent integrations or project adapters.

## Installation

Recommended: install directly with the skills CLI:

```bash
npx skills add https://github.com/AhmedRaza10987/ui-ux-design-intelligence-skill/tree/main/design-intelligence
```

To preview the skill before installing it, add `--list` to the command. To install manually, copy the complete design-intelligence/ directory into a location the agent can read.
2. Open or provide SKILL.md as the entry point.
3. Make sure the agent can also read the references/ directory.
4. For each task, provide only the relevant reference files listed in SKILL.md.
5. If the project has an adapter, provide only the adapter documents relevant to that task.
6. Follow the matching guide in integrations/ for agent-specific setup.

A folder copy alone does not guarantee that an agent will discover or load the skill. Configure the agent's supported instruction or skill mechanism, or explicitly provide the files in the task.

## Selecting references
- Read the task and identify the work areas.
- Use the reference table in SKILL.md.
- Load the relevant documents only.
- Load more references if the task expands.
- If a referenced file is missing, report it. Do not recreate it from memory.

## Selecting and loading an adapter
- Check adapters/ for a folder matching the current project.
- If no matching adapter exists, use the universal core only.
- Read the adapter README or index, if provided.
- Load only the documents relevant to the current task.
- Check whether the adapter is current and based on approved project sources.
- The universal core's approval, security, and protected-behavior rules always remain in force.

## Example: improving a checkout experience
Load SKILL.md, references/page-layouts.md, references/component-architecture.md, references/accessibility.md, references/reliability-and-recovery.md, and references/verification.md.
If a project adapter contains checkout, payment, or architecture rules, load only those relevant adapter documents too.

## Using it with an existing project
1. Inspect project documentation and the current implementation.
2. Understand users, roles, business goals, and important workflows.
3. Audit the existing design system before proposing changes.
4. Build or update the Component Registry and Page Usage Map.
5. Audit affected pages and complete workflows.
6. Present findings and a plan.
7. Wait for explicit approval.
8. Implement and verify the agreed changes.

## Creating a design system from scratch
1. Understand the business, users, workflows, devices, and constraints.
2. Propose a visual identity and design direction.
3. Define tokens, typography, spacing, shapes, icons, and motion.
4. Define reusable components and their relevant states.
5. Plan the application shell and navigation.
6. Establish dashboard and page-layout patterns.
7. Create a component showcase with realistic data.
8. Test responsive behavior, accessibility, and constrained-device performance.
9. Present the proposal and wait for approval before implementation.

## Agent integrations
- Claude Code: integrations/claude.md
- Gemini: integrations/gemini.md
- Codex: integrations/codex.md
- Other agents: integrations/manual.md

Each integration remains NOT VERIFIED until tested with a named version and recorded test result.

## Creating a project adapter
See adapters/README.md. Keep project-specific architecture, security, branding, components, and performance rules out of the universal references.

## Reporting problems
Use references/audit-and-reporting.md for findings and plans. Use references/verification.md to report page and workflow test results. Clearly separate measured, calculated, estimated, and NOT VERIFIED claims.

## License
This package is licensed under the MIT License. See [LICENSE](LICENSE) for the full terms.

## Known limitations
- Agent integrations are NOT VERIFIED until tested in the named agent versions.
- The package does not guarantee automatic skill discovery.
- Internal reference checks do not replace a complete Markdown lint or agent compatibility test.
- The universal core cannot know a project's private rules unless the relevant documentation or adapter is provided.

## Suggested release checks
1. Add the final MIT license text with the confirmed copyright holder.
2. Run link, file-reference, and Markdown checks across the full package.
3. Test each integration and record exact versions and results.
4. Review the universal core for project-specific content.
5. Review adapters separately and confirm permission to publish their contents.
6. Tag a release only after all required checks pass.
