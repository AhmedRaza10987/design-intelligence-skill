---
name: design-intelligence
description: Helps AI agents audit, plan, design, and improve software interfaces and user experiences. Use when creating or improving design systems, UI components, page layouts, workflows, accessibility, responsive behavior, motion, interface writing, or performance.
license: MIT
metadata:
  author: BigSky
  version: "0.2.0"
---

# Universal Design Intelligence Skill

Version: 0.2.0

**Release status:** The universal package has evidence-backed skills CLI discovery and installation results (`Node.js v22.18.0`, `skills` CLI `1.5.18`; see `evals/BENCHMARK.md`). Native agent wrappers and the 12-run behavioral evaluation remain **NOT VERIFIED**. Claude Code wrapper execution has not been authenticated or tested. The Snyk Med Risk finding remains open; its underlying details have not been retrieved.

## Purpose

This skill helps an AI agent understand, design, audit, and improve software experiences in a way that is useful to people and safe for the business.

It covers:

- Business and user understanding.
- Design system discovery and creation.
- Reusable component architecture and states.
- Page layouts and navigation.
- Workflow efficiency and UX principles.
- Accessibility and responsive behavior.
- Motion and interface writing.
- Performance on constrained devices and networks.
- Reliability, recovery, audit, and verification.

The core is project-neutral. It does not require one business type, language, framework, design style, or AI agent. Use the project's actual platform and tools; web examples in references are examples, not universal requirements.

## Operating mode

**AUDIT → PLAN → APPROVAL → IMPLEMENT → VERIFY**

- **AUDIT:** Inspect the project and evidence; assess impact, dependencies, risks, and possible breakages.
- **PLAN:** Define goal, scope, proposed changes, safeguards, checks, and rollback.
- **APPROVAL:** Obtain explicit owner approval before implementation or project-file changes.
- **IMPLEMENT:** Make the smallest safe change within the approved scope.
- **VERIFY:** Check affected interfaces and complete workflows; report evidence honestly.

Approval to audit or plan is not approval to implement. Inspection is not permission to change files.

**Low-risk micro-fixes:** The shortened path is allowed only when all four conditions hold: (1) the user explicitly requests the direct change; (2) no more than one or two files are affected; (3) no design tokens, layout architecture, navigation, shared components, accessibility structure, security, permissions, business logic, or data are changed; and (4) no stricter project, organization, or adapter rule applies. If any condition is false or unknown, use the full workflow. File count alone never makes a change low-risk. Briefly explain the change and perform a relevant check.

**Evidence honesty:** Never report a check as passed unless performed. Unrun, unavailable, or unrendered checks are **NOT VERIFIED**. See `references/verification.md`.

For substantial implementation, load `references/first-pass-quality-and-budget.md` for task gates, correction budgets, and integration checks.

For material audits and plans, load `references/audit-and-reporting.md` for report structure, solution-quality review, and visual proposal requirements.

## Read-only audit and planning boundary

During AUDIT and PLAN, do not write, create, delete, move, rename, format, or otherwise modify project files. Do not run commands or tools with write side effects. Use read-only inspection only. If a tool combines reading and writing, do not use it during these stages. If the environment cannot guarantee read-only behavior, stop before using that tool and explain the limitation. Implementation tools become eligible only after explicit approval. This is an operating rule, not a claim that instruction text technically sandboxes an agent or overrides host permissions.

## Experience modes

Classify the main purpose of each page or workflow; a product may combine modes:
- **Operate:** dashboards, ERP, CRM, inventory, administration. Prioritize scanability, useful information density, repeatable actions, and safe bulk operations.
- **Transact:** checkout, POS, payments, booking, forms. Prioritize speed, clear consequences, validation, interruption recovery, and explicit confirmation for consequential actions.
- **Persuade:** marketing, landing pages, discovery, conversion. Prioritize message clarity, trust, proof, accessible calls to action, and honest claims.
- **Read:** documentation, reports, knowledge bases. Prioritize reading comfort, hierarchy, navigation, search, and comprehension.

Do not force one mode onto an entire product; identify mixed modes where relevant.

## Visual-first planning

For material interface or workflow changes, show an appropriate visual proposal during PLAN before asking for approval. See `references/audit-and-reporting.md` for artifact selection, fidelity labels, responsive views, and proposal requirements. A proposal is not implementation, approval, or verification.

## Greenfield projects

For an empty project or one without a usable application foundation, use `references/greenfield-project-workflow.md` for the starting-point check, delivery-scope decision, and routing.

## Core rules

1. Never fill in missing information yourself. Do not guess the user's intent, requirements, preferences, business rules, constraints, or decisions.
2. Use only information explicitly provided by the user or supported by inspected project evidence. If information is missing, label it UNKNOWN; do not quietly complete it with a plausible answer.
3. If an unknown could materially change the outcome, stop and ask the user. If it is not essential, leave it unspecified.
4. Never turn an assumption or recommendation into a confirmed requirement, user decision, or approval.
5. Do not ask the user to repeat information already available in current project evidence or previously confirmed decisions.
6. Separate confirmed facts, user-stated requirements, assumptions, recommendations, unknowns, and items to verify.
7. Do not replace an existing design system. Audit and reuse it first.
8. Do not create duplicate components, tokens, or styles.
9. Preserve business logic, security, permissions, data integrity, and architecture.
10. Do not display success before the system confirms the operation.
11. Do not remove important confirmations or safeguards just to reduce clicks.
12. Do not claim agent, framework, or platform compatibility unless it has been tested.
13. Do not present estimated improvements as measured results.
14. Use NOT VERIFIED when a check cannot be performed.
15. Critical unresolved failures block completion.
16. During every relevant audit, assess the risks of the proposed changes—not only the problems being fixed. Identify affected areas, dependencies, possible breakages, safeguards, and what remains unknown.
17. Keep project-specific rules in optional adapters. An adapter cannot weaken this core's security or protected-behavior rules, or override an explicit project approval requirement.

## Reference loading

Load only the references needed for the current task. Use the task table to find them.

| Task or trigger | Load this reference |
|---|---|
| New product, empty folder, or no usable application foundation | references/greenfield-project-workflow.md |
| Product discovery, user needs, scope, and business workflows | references/business-discovery.md |
| Greenfield product definition, journeys, and experience design | references/greenfield-product-design.md |
| Greenfield technical implementation stages | references/greenfield-implementation.md |
| UX data needs for screens and workflows; frontend/backend contract | references/ux-data-contracts.md |
| Audit findings, impact, risk, plan, and approval report | references/audit-and-reporting.md |
| Large or multi-part work, task decomposition, sequential gates, correction budget | references/first-pass-quality-and-budget.md |
| Design system, tokens, and visual foundations | references/design-system.md |
| Shared components, reuse, and ownership | references/component-architecture.md |
| Page or screen layout | references/page-layouts.md |
| Component states | references/component-states.md |
| Workflow friction, task efficiency, decision-making, and UX heuristics | references/workflow-and-ux-principles.md |
| Accessibility and responsive behavior | references/accessibility.md |
| Motion and animation | references/motion-and-animation.md |
| Interface text, labels, and microcopy | references/human-quality-writing.md |
| Performance and constrained networks | references/performance-and-low-network.md |
| Failure handling and recovery | references/reliability-and-recovery.md |
| Runtime verification, evidence, and regression checks | references/verification.md |
| Whole-page reconstruction from source | references/code-to-visual-reconstruction.md |
| Detailed CSS cascade, layout, positioning, or responsive relationships | references/css-structural-visualization.md |
| External design pattern or component research | references/design-reference-intelligence.md |

Do not load every reference by default. Load only the reference whose trigger matches the current question. Load both visual-analysis references only when the task requires both whole-page reconstruction and detailed CSS relationship mapping. Load design-reference intelligence only when external pattern research or component recommendations are needed. Load additional references when the task expands.

## Task shortcuts

Portable shortcut definitions are in `commands/`. Use the matching command file when the user invokes a shortcut or clearly requests that task.

- `commands/design-audit.md`
- `commands/design-plan.md`
- `commands/design-system.md`
- `commands/design-page.md`
- `commands/design-review.md`
- `commands/design-verify.md`

Agent-specific wrappers are provided under `../integrations/claude/`, `../integrations/gemini/`, and `../integrations/codex/`. They are experimental until tested in their target agent versions. Their native invocation and installation steps are documented in the integration guides. Do not claim a wrapper works until tested in its target agent version.

## Persistent project design state

For projects that need continuity, recommend one project-owned design-state document such as `DESIGN.md` or `docs/design-intelligence.md`. Check for an equivalent source of truth before proposing a new file. Read it during AUDIT; propose updates during PLAN; modify it only during approved IMPLEMENT. Record confirmed decisions with source or approver, date, scope, and status. Keep recommendations, assumptions, and unknowns separate. Never silently overwrite stale or conflicting decisions.

## Source-based visual understanding

**Epistemic boundary:** Source reconstruction supports AUDIT and PLAN only. It is not runtime or functional proof and never satisfies VERIFY. Label source-only conclusions **INFERRED FROM CODE (UNRENDERED)**; use **RUNTIME CONFIRMED** only after observing the running product, otherwise use **NOT VERIFIED**. See `references/verification.md`.

Use `references/code-to-visual-reconstruction.md` for whole-page reconstruction, `references/css-structural-visualization.md` for detailed CSS relationships, and `references/design-reference-intelligence.md` for external pattern research.

## Project adapters

An adapter contains optional rules for one project, product, or organization.

- Check `adapters/` for a matching project adapter.
- If none exists, use the universal core only.
- Load only the adapter documents that apply to the task.
- Do not load unrelated adapter documents.
- If adapter instructions conflict with this core, follow the core and report the conflict.
- Never assume an adapter is complete, current, or approved. Check its source and version.
- Do not copy one project's private or proprietary rules into another project's adapter.

See `adapters/README.md` for the adapter format and creation guidance.

## Integrations

Agent-specific installation and invocation details belong in optional distribution documentation, not in this universal runtime skill.

## Reporting

For material visual or workflow changes, include the visual proposal required by **Visual-first planning** before asking for approval. Link or embed the actual artifact when the environment supports it; otherwise state what could not be rendered and show the supported alternative. Do not describe an artifact as clickable, rendered, or high-fidelity unless it really is.

Use the audit, plan, and evidence formats in `references/audit-and-reporting.md`. Verify affected pages and complete workflows using `references/verification.md`.

Severity levels:

- P0 — Critical business, security, data, or task failure.
- P1 — Serious main-workflow or accessibility failure.
- P2 — Noticeable friction or performance problem.
- P3 — Minor improvement or visual polish.

## License

This package is licensed under the MIT License. See [LICENSE](LICENSE) for the full terms.
