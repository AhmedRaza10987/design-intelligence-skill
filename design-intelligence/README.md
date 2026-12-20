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
- Source-based page understanding from HTML, CSS, JavaScript, and assets without requiring screenshots.
- CSS layout and hierarchy maps, plus hybrid live/local design-reference discovery.
- Page layouts, navigation, and workflow efficiency.
- UX principles and accessibility.
- Responsive behavior and interface writing.
- Motion and interaction feedback.
- Performance on constrained devices and networks.
- Reliability, recovery, audit, and verification.\n- Foundation-first planning, task decomposition, sequential quality gates, and bounded correction loops.

## How it works
1. Provide the agent with SKILL.md.
2. Follow AUDIT → PLAN → APPROVAL → IMPLEMENT → VERIFY by default.
3. Load only the references needed for the current task.
4. Load a project adapter only when one exists and applies.
5. Record evidence, test results, and anything not verified.

A low-risk micro-fix may use a shortened process only when the user explicitly asks for the direct change and no stricter project approval rule applies. The core is the shared source of truth. Do not duplicate its instructions inside agent integrations or project adapters.

## Installation

Recommended: install directly with the skills CLI:

```bash
npx skills add https://github.com/AhmedRaza10987/ui-ux-design-intelligence-skill/tree/main/design-intelligence
```

This follows the CLI's direct GitHub skill-folder URL format. A successful live installation test for this repository is still NOT VERIFIED. If installation fails, check the installed CLI's current Node.js and CLI version requirements, or use the manual method below.

For manual installation, copy the complete `design-intelligence/` directory into a location the agent can read. Then:

1. Open or provide `SKILL.md` as the entry point.
2. Make sure the agent can also read the `references/` directory.
3. Provide only the relevant references listed in `SKILL.md`.
4. Provide only adapter documents relevant to the current project.
5. Follow the matching guide in `integrations/` for agent-specific setup.

A folder copy alone does not guarantee that an agent will discover or load the skill. Configure the agent's supported instruction or skill mechanism, or explicitly provide the files in the task.

## Updates

See the [Update Guide](../UPDATE.md) for checking and installing updates, manual installations, and agent-specific shortcut wrappers. The standard CLI uses explicit update commands; background updates are not automatic.

## Shortcuts

Six portable shortcut definitions are provided in `commands/`:

| Shortcut | Purpose |
|---|---|
| `design-audit` | Audit an existing interface or workflow; read-only |
| `design-plan` | Prepare an ordered implementation plan; no changes |
| `design-system` | Audit and plan a design system; no changes |
| `design-page` | Audit and plan one page or screen; no changes |
| `design-review` | Review usability and design quality; read-only |
| `design-verify` | Verify completed work against an approved plan; no fixes |

Native invocation depends on the agent:
- **Claude Code:** copy `integrations/claude/commands/*.md` into the project's `.claude/commands/` folder. Use `/design-audit`, `/design-plan`, etc.
- **Gemini CLI:** copy `integrations/gemini/commands/*.toml` into the project's `.gemini/commands/` folder. Use the matching `/design-audit` style command.
- **Codex:** copy each folder under `integrations/codex/skills/` into the project's `.agents/skills/` folder. Invoke with `$design-audit`, `$design-plan`, etc., or select from `/skills`. These are skill invocations, not custom slash commands.

The wrappers point to the portable definitions and universal core. Keep the full package available so those paths can be read. All native wrappers are EXPERIMENTAL and NOT VERIFIED in live agent versions. When you update the package, recopy any wrappers you previously copied into separate agent configuration folders; those separate copies are not guaranteed to update with the core skill.

## Experience modes

Classify the dominant page purpose: **Operate** (dashboards/business tools), **Transact** (checkout/forms), **Persuade** (marketing/discovery), or **Read** (documents/reports). A product or page can combine modes.

## UX data contracts and backend boundaries

For important screens and workflows, define what data and actions the interface needs, including field meaning, validation feedback, availability, timing, permissions, and relevant states. This UX data contract describes the experience requirements; it does not prescribe database, API, authentication, security, or transaction implementation. Those remain governed by the project's engineering rules and adapters. See the UX data contract boundary in `references/greenfield-project-workflow.md`.

## Persistent project design state

For ongoing work, the skill may use one project-owned `DESIGN.md` or `docs/design-intelligence.md` as the source of approved design decisions. It checks for an existing equivalent first, reads it during audit, and updates it only during approved implementation. Recommendations and unknowns remain separate from approved decisions.

## Selecting references

For source-based page understanding, load `references/code-to-visual-reconstruction.md` and `references/css-structural-visualization.md`. For component research and comparisons, load `references/design-reference-intelligence.md`. The optional `references/library/` folder is a template for a project-owned reference catalogue, not an automatic online database.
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

## Starting a new product from an empty folder

The skill also supports greenfield projects where there is no existing application or design system. It first inspects the folder and supplied documents, then helps define the product, user journeys, visual direction, design system, screens, and interactions. The user reviews and approves the design before substantial implementation.

Design is the main deliverable; building is optional. The user chooses the scope: design only, design + frontend, design + frontend + backend, or design for an existing backend. The skill never assumes backend development is required. It still considers technical, data, security, and integration constraints during discovery so the design is feasible. Only the approved implementation stages are performed, then verified at the level appropriate to the chosen scope.

See `references/greenfield-project-workflow.md` for the full process. The normal AUDIT → PLAN → APPROVAL → IMPLEMENT → VERIFY rules still apply at every material stage.

## Agent integrations
- Claude Code: integrations/claude.md
- Gemini: integrations/gemini.md
- Codex: integrations/codex.md
- Other agents: integrations/manual.md

Each native wrapper remains NOT VERIFIED until tested with a named version and recorded test result.

## Creating a project adapter

See adapters/README.md. Keep project-specific architecture, security, branding, components, and performance rules out of the universal references.

## Evaluation

`../evals/cases.json` contains adversarial behavior cases. Use `../evals/evaluator.md` to compare runs with and without the skill under the same model, agent, settings, and project fixture. Record model/agent versions, repeated runs, pass rates, and token overhead. Do not publish benchmark claims until tests have actually run.

## Reporting problems

Use references/audit-and-reporting.md for findings and plans. Use references/first-pass-quality-and-budget.md for large-task planning, sequential gates, and correction limits. Use references/verification.md to report task, page, and workflow test results. Clearly separate measured, calculated, estimated, and NOT VERIFIED claims.

## License

This package is licensed under the MIT License. See [LICENSE](LICENSE) for the full terms.

## Known limitations
- Agent integrations and shortcut wrappers are NOT VERIFIED until tested in the named agent versions.
- The package does not guarantee automatic skill discovery.
- Internal reference checks do not replace a complete Markdown lint or agent compatibility test.
- The universal core cannot know a project's private rules unless the relevant documentation or adapter is provided.

## Suggested release checks
1. Run link, file-reference, and Markdown checks across the full package.
2. Test each integration and shortcut in named agent versions and record exact versions and results.
3. Review the universal core for project-specific content.
4. Review adapters separately and confirm permission to publish their contents.
5. Tag a release only after all required checks pass.
