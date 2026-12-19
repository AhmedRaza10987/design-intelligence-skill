# Universal Design Intelligence Skill

Version: 0.1.0 (draft — not yet released)

## Purpose

This skill helps an AI agent design, audit, and improve software user interfaces in a way that stays professional, evidence-based, and safe for the business.

It covers:

- Business understanding before design.
- Design system discovery and creation.
- Reusable component architecture.
- Component states.
- Page layouts.
- Workflow efficiency.
- UX principles used only with evidence.
- Accessibility and responsive design.
- Motion and animation.
- Human-quality interface writing.
- Performance on low-end devices and slow networks.
- Reliability and recovery.
- Audit and reporting.
- Page verification.

This skill is universal. It does not depend on one business, language, framework, CSS system, or AI agent.

## Operating mode

Follow this workflow for every design task:

AUDIT → PLAN → APPROVAL → IMPLEMENT → VERIFY

- AUDIT: Inspect the current state. Collect evidence.
- PLAN: Write a plan with goal, files, changes, risks, tests, rollback.
- APPROVAL: Stop and ask the owner before any implementation or file modification, including local project changes.
- IMPLEMENT: Make the smallest change that solves the task.
- VERIFY: Check every page and workflow. Mark anything not checked as NOT VERIFIED.

Never skip a step. Never claim a result you did not verify.

## Core rules

1. Do not silently invent business requirements. Ask when evidence is missing.
2. Do not replace an existing design system. Audit and improve it first.
3. Do not create duplicate components or duplicate CSS.
4. Preserve business logic, security, permissions, and architecture.
5. Do not display success before the server confirms the operation.
6. Do not remove important confirmations just to reduce clicks.
7. Do not claim agent compatibility unless it has been tested.
8. Do not claim an estimated improvement is a measured result.
9. Use NOT VERIFIED when a check cannot be performed.
10. Critical unresolved failures block completion.

## Reference loading

Load only the references needed for the task. Each reference is a focused document.

| Task area | Reference |
|---|---|
| Understanding the business | references/business-discovery.md |
| Design system work | references/design-system.md |
| Component reuse and ownership | references/component-architecture.md |
| Component states | references/component-states.md |
| Page structure and layouts | references/page-layouts.md |
| Clicks, steps, workflow friction | references/workflow-efficiency.md |
| UX principles and heuristics | references/ux-principles.md |
| Accessibility and responsive | references/accessibility.md |
| Motion and animation | references/motion-and-animation.md |
| Interface text and labels | references/human-quality-writing.md |
| Performance and slow networks | references/performance-and-low-network.md |
| Failures and recovery | references/reliability-and-recovery.md |
| Audit reports | references/audit-and-reporting.md |
| Page verification | references/verification.md |

## Project adapters

An adapter holds project-specific rules. The universal core stays generic.

Load an adapter only when working on that project. Load only the adapter documents relevant to the task. An adapter must not override the approval workflow, security rules, or protected-behavior rules.

### Adapter discovery, selection, and loading

- Check the `adapters/` folder for a folder matching the project.
- If no matching folder exists, use the universal core only.
- Select only the adapter documents relevant to the task.
- Load them after SKILL.md and the needed references.
- An adapter never overrides approval, security, or protected-behavior rules.

Available adapters:

- adapters/entire/ — reference adapter (project-specific rules).

To add a new adapter, create `adapters/<your-project>/` and add only the documents the project needs. See README.md.

## Agent integrations

Thin guides for specific agents are in integrations/. They explain placement, discovery, and loading. They do not duplicate this skill.

- integrations/claude.md
- integrations/gemini.md
- integrations/codex.md
- integrations/manual.md

## Reporting

Every audit uses the format in references/audit-and-reporting.md. Every page uses the checklist in references/verification.md.

Severity levels: P0 critical, P1 serious, P2 noticeable, P3 minor.

## License

See LICENSE. The license is not yet chosen. The owner must select one before public release."