# Universal Design Intelligence Skill

## What it is

A reusable skill that helps AI coding agents design, audit, and improve software user interfaces. It is evidence-driven and business-aware. It works across business types, languages, frameworks, and agents.

It is not a generic UI checklist. It is a small design engineering system.

## Who can use it

- AI coding agents (Claude Code, Gemini, Codex, and others).
- Designers and engineers working with AI agents.
- Teams that want a consistent design process.

## How it works

1. The agent reads SKILL.md first.
2. It follows the workflow: AUDIT → PLAN → APPROVAL → IMPLEMENT → VERIFY.
3. It loads only the references needed for the task.
4. It loads a project adapter only when working on that project.
5. It reports findings in a consistent format.

The universal core stays generic. Project-specific rules live in adapters.

## Installation

1. Copy the `design-intelligence/` folder to your agent's skill location.
2. Set SKILL.md as the entry point.
3. Load references on demand using the task table in SKILL.md.
4. Load an adapter only when working on that project.
5. See integrations/ for agent-specific placement.

## How an agent selects references

- Read the task.
- Match it to the table in SKILL.md under Reference loading.
- Load only the listed references.
- Do not load all references by default.

## How an agent selects and loads an adapter

- Match the project name to a folder under `adapters/`.
- If no folder exists, use the universal core only.
- Load only the adapter documents relevant to the task.
- Load them after SKILL.md and the needed references.
- An adapter cannot override approval, security, or protected-behavior rules.

## Example: loading references and an adapter

Task: improve the checkout page.

- Load references/page-layouts.md, references/component-architecture.md, and references/accessibility.md.
- If the project has an adapter, load only the adapter document that covers project contracts or components, if needed.

## Agent integrations

- Claude Code: integrations/claude.md
- Gemini: integrations/gemini.md
- Codex: integrations/codex.md
- Manual / other agents: integrations/manual.md

Compatibility with each agent is NOT VERIFIED until tested and recorded.

## Optional adapters

An adapter holds project-specific rules such as architecture contracts, branding, components, and performance profiles.

- adapters/entire/ — reference adapter (project-specific rules).

### How to add a new adapter

1. Create `adapters/<your-project>/`.
2. Add only the documents the project needs.
3. Write project-specific rules in those documents.
4. Keep the universal core unchanged.
5. Do not let the adapter override approval, security, or protected-behavior rules.
6. Do not copy another project's adapter content into an unrelated project.

## Using it with an existing project

1. Run business discovery (references/business-discovery.md).
2. Audit the existing design system (references/design-system.md).
3. Build a component registry (references/component-architecture.md).
4. Audit pages and workflows.
5. Plan changes. Get approval.
6. Implement. Verify each page.

## Creating a design system from scratch

1. Understand the business and users.
2. Propose a visual identity.
3. Define tokens, typography, spacing, shapes, icons, motion.
4. Define reusable components.
5. Design the application shell and navigation.
6. Design dashboard foundations.
7. Define page layouts.
8. Create a component showcase with realistic data.
9. Get approval before implementation.

## Reporting problems

Use the audit format in references/audit-and-reporting.md. Include evidence, severity, risks, and items not checked.

## License decision required

The LICENSE file is not yet filled in. The owner must choose a license before public release. No license is granted until a choice is made. Until then, treat the package as all rights reserved by the owner. Options:

- MIT: simple, permissive, widely used.
- Apache 2.0: permissive with patent grant.
- GPL 3.0: copyleft; requires derivatives to stay open.
- BSD 2/3-Clause: permissive.
- CC BY 4.0: for documentation-only content.

## Known limitations

- Agent integrations are not tested in this environment. Marked NOT VERIFIED.
- No automated checks exist yet for cross-reference integrity beyond manual review.
- The Entire adapter is derived from project docs available in this workspace; some Entire-specific skill documents referenced in the source prompt were not available and could not be copied.

## Suggested next steps for public release

1. Choose a license.
2. Test each agent integration and record results.
3. Add a component showcase example.
4. Add a sample adapter for a second project type.
5. Publish with a version tag."