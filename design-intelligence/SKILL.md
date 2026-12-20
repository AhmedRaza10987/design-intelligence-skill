---
name: design-intelligence
description: Helps AI agents audit, plan, design, and improve software interfaces and user experiences. Use when creating or improving design systems, UI components, page layouts, workflows, accessibility, responsive behavior, motion, interface writing, or performance.
license: MIT
metadata:
  author: BigSky
  version: "0.1.0"
---

# Universal Design Intelligence Skill

Version: 0.1.0 (draft — not yet released)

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

Default workflow:

AUDIT → PLAN → APPROVAL → IMPLEMENT → VERIFY

- AUDIT: Inspect the current project, documentation, design system, business workflows, and available evidence. Assess the potential impact and risks of likely changes, including dependencies and possible breakages.
- PLAN: Explain the goal, affected files or areas, proposed changes, dependencies, risks, safeguards, tests, and rollback.
- APPROVAL: Get explicit approval from the authorized owner before implementation or project-file changes.
- IMPLEMENT: After approval, make the smallest safe change that solves the agreed problem.
- VERIFY: Check the affected pages and complete user workflows. Mark anything not checked as NOT VERIFIED.

### Low-risk micro-fixes

For a change to qualify for the shortened micro-fix path, all four conditions must be true: (1) the user explicitly asks for that direct change; (2) no more than one or two files are affected; (3) no design tokens, layout architecture, navigation, shared components, accessibility structure, security, permissions, business logic, or data are changed; and (4) no stricter project, organization, or adapter rule applies. If any condition is false or unknown, use the full AUDIT → PLAN → APPROVAL → IMPLEMENT → VERIFY workflow. File count alone never makes a change low-risk. The shortened path still requires a brief explanation and a relevant check.

Approval to audit or plan is not approval to implement. A request to inspect is not permission to change files. Never claim a result you did not verify.

**Evidence honesty:** Never report a check as passed unless it was actually performed. Unrun, unavailable, or unrendered checks are **NOT VERIFIED**. Use `references/verification.md` for the full evidence labels and verification procedure.

### Understanding and recommendation

Before making a material design or UX recommendation, briefly share:
- **My understanding:** what the user is asking for, the goal, and the relevant constraints, based on confirmed information.
- **My recommendation:** what you recommend and why, including important trade-offs where useful.
- **Unknowns:** missing details that could change the recommendation.

Keep the user's stated requirements separate from your interpretation and your own recommendation. A recommendation is advice, not a requirement or permission to implement it. Ask the user to correct your understanding when ambiguity could materially change the result. Do not repeat this section mechanically for tiny or purely factual tasks.

### Think before building

Before creating or changing a component, page, design system, workflow, feature, or other substantial solution, challenge the first idea:

- Is there a better way to achieve the same user goal?
- Is there a simpler or cleaner approach?
- Can an existing component, pattern, tool, or project capability be reused?
- Can unnecessary code, files, dependencies, steps, or moving parts be avoided?
- Will the simpler option remain clear, accessible, reliable, secure, maintainable, and fit for the user's needs?

Choose the simplest effective solution that fully meets the confirmed requirements. Do not optimize only for fewer lines of code or fewer clicks. A shorter solution is not better if it makes the result harder to understand, maintain, use, or secure.

For meaningful choices, compare realistic alternatives and explain the recommended option and important trade-offs in the plan. For tiny or obvious changes, perform this check silently; do not create needless analysis or delay. Do not invent alternatives just to fill a comparison. This rule does not authorize implementation or weaken the approval workflow.

### Large-task preparation, foundation-first order, and quality budget

For substantial or multi-part implementation, load `references/first-pass-quality-and-budget.md` during PLAN and follow it during IMPLEMENT and VERIFY.

Before generation, inspect the project and define the foundations, dependencies, responsive requirements, acceptance criteria, and verification approach. Decompose the work into meaningful ordered tasks. Establish page/product structure and responsive behavior early; do not postpone responsiveness until all detailed pages are built. Adapt the sequence to actual project evidence and dependencies rather than following a fixed template.

After the overall plan is approved, implement tasks sequentially. Verify each task against measurable acceptance criteria before starting dependent tasks. Keep a concise task ledger for large work. Default to no more than two targeted correction rounds per task; unresolved mandatory checks block dependent work and must be reported. Finish with cross-task integration and full-workflow verification. Do not apply this overhead to trivial changes.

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

For material work that changes what a user sees or how a user completes a task, make the proposed result visible before asking for approval. A text description alone is not enough when the user needs to judge layout, hierarchy, visual direction, or interaction flow.

Choose the clearest visual artifact for the task:

- **UI or page work:** show a proposed wireframe or visual mockup. Use a higher-fidelity mockup or clickable prototype when the available tools support it and visual details materially affect the decision.
- **Multi-screen or workflow work:** show the screen sequence and a flow diagram, plus representative screen layouts.
- **Design-system work:** show the proposed color roles, typography, spacing, shapes, and representative components in a compact visual preview or component showcase.
- **Technical or non-visual work:** use an architecture diagram, data-flow diagram, sequence diagram, or flowchart. Do not force a screen mockup onto work that has no visual interface.

The visual proposal must make the important decisions understandable: page structure, content hierarchy, component placement, navigation, key interactions, and relevant states. Include desktop and mobile views when responsive behavior could change the decision. Include before/after views when improving an existing interface would benefit from comparison.

Label the artifact honestly:
- **Concept / rough wireframe:** communicates structure; not a finished visual design.
- **Visual mockup:** communicates intended appearance; not proof that the implementation will match.
- **Prototype:** communicates the interactions that are actually represented; do not imply unbuilt behavior works.
- Mark uncertain or unconfirmed details as UNKNOWN, proposed, or NOT VERIFIED. Never present an assumption as a confirmed requirement.

Use actual rendered previews, mockups, or prototypes when available. A text diagram or ASCII sketch can clarify structure, but it is not a visual mockup and must not be presented as one. If the available environment cannot produce the appropriate visual artifact, state that limitation and offer the clearest supported alternative before treating the plan as ready for approval.

Show the visual artifact alongside a concise explanation of what the user is being asked to approve: structure, visual direction, component placement, interactions, responsive behavior, and important trade-offs. If the user requests changes, revise the proposal and show it again before implementation.

A visual proposal is part of PLAN, not implementation or verification. It does not authorize code changes, and a mockup does not prove the running product works. Continue to require explicit approval, then implement and verify the actual result.

For tiny text-only fixes or purely factual tasks, do not create unnecessary visuals. Use judgment; visual-first planning applies when a visual or structural decision materially affects the result.

## Greenfield projects

For an empty or near-empty project, first inspect what actually exists and establish the user's delivery scope: design only, design + frontend, design + frontend + backend, or design for an existing backend. Backend implementation is never assumed; only the selected and approved stages may run.

Use `references/greenfield-project-workflow.md` for the entry workflow and scope decision. Load `references/greenfield-product-design.md` for product definition, journeys, experience design, and design approval. Load `references/greenfield-implementation.md` only for implementation stages included in the selected scope.

### UX data contract boundary

Before frontend implementation, define what information, actions, validation feedback, availability, timing, permissions, and states the interface needs. This UX data contract describes experience requirements; it does not prescribe database design, server architecture, API implementation, authentication, security controls, or transaction handling. Keep the contract separate from backend engineering decisions. See `references/ux-data-contracts.md`.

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
| Workflow friction, efficiency, and UX heuristics | references/workflow-efficiency.md and references/ux-principles.md |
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

When inspecting an existing interface, reconstruct its likely appearance from HTML/templates, CSS, JavaScript, configuration, content, and assets. A screenshot is not required. Produce a Visual Structure Map and explain important layout, style, responsive, and dynamic-state relationships. Use the evidence labels and recording rules defined in `references/verification.md`. This reconstruction is for AUDIT and PLAN only. It is not visual or functional proof, cannot satisfy the VERIFY gate, and must never be reported as a passed verification. Do not claim pixel-perfect rendering from source alone.

Use `references/code-to-visual-reconstruction.md` for whole-page source reconstruction. Use `references/css-structural-visualization.md` when tracing detailed CSS structure, cascade, positioning, or responsive relationships. Use both only when both scopes are required. Use `references/design-reference-intelligence.md` when searching for patterns or recommending component combinations.

Source reconstruction supports AUDIT and PLAN only. It never satisfies VERIFY. VERIFY requires checks of the actual running interface and relevant user workflows using available browser, runtime, device, or manual methods. If those checks cannot be performed, mark them NOT VERIFIED.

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

## Agent integrations

Agent-specific setup guides and native wrappers are maintained in the repository-root `integrations/` directory. They are distribution documentation, not part of this standalone universal runtime package. They do not duplicate this skill or guarantee automatic discovery.

- Repository-root `integrations/` contains agent-specific guides and wrappers; these are maintained outside the standalone universal runtime package.

Follow the actual loading method available in the installed agent. If automatic loading is not configured, provide the entry file and required references explicitly.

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
