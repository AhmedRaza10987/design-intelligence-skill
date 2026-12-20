# First-Pass Quality, Task Decomposition, and Budget Control

Use this reference for substantial implementation work, especially large requests with multiple pages, features, workflows, or dependent changes. Do not add this process to trivial one-line fixes.

## 1. Before generation: implementation readiness

Before writing code or changing files:

1. Restate the confirmed goal and intended outcome.
2. Inspect the relevant project structure, architecture, design system, existing components, assets, conventions, and available test commands.
3. Identify the target users, workflows, supported devices, and responsive requirements from evidence.
4. Record reuse opportunities, duplication, conflicts, missing information, and technical constraints.
5. Define what must be true before implementation can start.
6. Confirm the approved scope and identify any implementation dependency that could block the first task.

Use [audit-and-reporting.md](audit-and-reporting.md) for the detailed solution-quality check, reuse/simplification assessment, change-impact mapping, dependency tracing, risk ratings, safeguards, and rollback planning. Keep implementation-readiness notes here focused on task execution; do not repeat the full audit checklist.

For material UI work, the plan must include the visual proposal required by the core skill. Include structure, hierarchy, representative states, and responsive views where they affect the decision. A visual mockup is not proof of implementation.

## 2. Foundation-first planning

For large or multi-part work, do not start with detailed screens or isolated features and leave the foundation until the end. Identify the foundation and dependency order first.

The plan must establish, as relevant:

- **Product/page structure:** application shell, navigation, page inventory, information architecture, page hierarchy, and content regions.
- **Responsive structure:** supported breakpoints or layout ranges, desktop/tablet/mobile behavior, navigation changes, content reflow, overflow rules, and touch/input differences. Responsive behavior is planned early, not postponed to the final polish stage.
- **Design foundation:** existing or approved tokens, typography, spacing, color roles, component patterns, and interaction conventions.
- **Component and data foundations:** shared components, ownership, contracts, states, and integration boundaries.
- **Detailed page and workflow work:** screens, components, interactions, and states built on the approved foundation.
- **Polish and integration:** visual refinement, cross-page consistency, and complete workflow checks.

This is a planning principle, not a fixed universal sequence. Adapt the order to actual dependencies and the user's scope. For example, an existing design system should usually be reused rather than rebuilt. If a dependency requires a different order, explain why in the plan and obtain approval for a material scope or approach change.

Do not treat responsiveness as a final separate pass. Define responsive constraints while establishing page structure, implement responsive behavior as the relevant foundation and components are built, and verify it at each applicable task gate. Later changes must not unnecessarily break previously verified layouts.

## 3. Decompose large work into manageable tasks

Before implementation, split a large request into a small number of meaningful, ordered tasks. Do not split trivial work into needless micro-tasks.

Give every task:

- A stable task ID and short name.
- One clear deliverable and bounded scope.
- Measurable acceptance criteria that describe observable outcomes.
- Dependencies on earlier tasks, if any.
- The files, pages, components, or workflows expected to change, where known.
- Relevant checks and evidence required to pass.
- A risk note when the task can affect shared behavior, data, permissions, or architecture.

Order tasks by dependency, foundation, and risk—not merely by the order in which the user described them. A task must not quietly absorb unrelated work. If implementation reveals a material new requirement, a risky dependency, or a scope change, stop and ask for approval.

### Task sizing

A task should be small enough that the agent can understand its context, implement it, and verify it without losing track of the original goal. It should still deliver a meaningful piece of work. Avoid both giant mixed tasks and meaningless one-line fragments.

### Example: CRM redesign

A reasonable plan might be:

1. **CRM-01 — Structure:** establish the application shell, navigation, dashboard/page hierarchy, content regions, and information architecture.
2. **CRM-02 — Responsive foundation:** define and implement the responsive shell, navigation behavior, breakpoints/layout ranges, and page reflow rules.
3. **CRM-03 — Design system and shared components:** reuse or define approved tokens and shared components needed by the pages.
4. **CRM-04 — Core dashboard:** implement the dashboard layout, data presentation, and relevant states.
5. **CRM-05 — Remaining pages and workflows:** implement each page or coherent workflow in dependency order.
6. **CRM-06 — Integration and refinement:** align shared patterns and resolve cross-page inconsistencies.
7. **CRM-07 — Final verification:** test complete workflows, responsive layouts, accessibility, and regressions.

This is an example only. Inspect the actual CRM and adapt the sequence; do not assume these exact tasks or requirements.

## 4. Sequential implementation gates

After the overall plan is approved, the agent may proceed through the approved tasks without asking for approval after every task.

For each task, follow this loop:

1. Confirm its dependencies are complete.
2. Implement only the task's approved scope.
3. Run its task-specific acceptance checks.
4. Record evidence and mark each criterion PASS, FAIL, or NOT VERIFIED.
5. If checks fail, fix the cause within the correction budget and rerun the focused checks.
6. Mark the task COMPLETE only when all required checks pass.
7. Move to the next dependent task only after the current task passes.

A failed or unverified mandatory check means the task is BLOCKED, not complete. Do not build dependent work on a failed foundation. Independent tasks may continue only when they do not depend on the blocked work and doing so is safe; explain the dependency decision.

Task-level checks should be proportionate to the task. Do not rerun every project test after every small task when a focused test gives sufficient evidence. Run the broader integration and regression checks at the appropriate milestones and at the end.

## 5. Progress ledger

For substantial work, maintain a concise ledger visible in progress updates:

| ID | Task | Acceptance check | Status | Evidence / blocker |
|---|---|---|---|---|
| T-01 | Foundation | Defined structural and responsive rules | NOT STARTED | — |
| T-02 | Core implementation | Task-specific checks pass | BLOCKED | Depends on T-01 |

Use clear statuses such as NOT STARTED, IN PROGRESS, BLOCKED, COMPLETE, and NEEDS INPUT. Do not mark a task complete based only on code generation or an agent's confidence.

Provide concise, meaningful progress updates at task boundaries or when a blocker appears. Do not flood the user with commentary for every small action. The final report is delivered when the approved work is complete or must stop because of a blocker.

## 6. Correction budget

Default to a maximum of **two targeted correction rounds per task** after its first implementation/check. A correction round means one focused attempt to address the current set of related failures, followed by the relevant re-checks. It is not permission for two broad rewrites.

- Fix P0/P1 issues first. A critical or serious unresolved issue blocks completion; never hide it to stay within budget.
- Prioritize root causes and related failures together rather than patching symptoms one by one.
- Prefer the smallest safe correction. Avoid unrelated refactoring, redesign, or scope expansion.
- After a correction, rerun the failed checks and any directly affected regression checks.
- Do not repeat the full suite unless the change or risk makes that necessary.
- Report P2/P3 issues that do not justify further correction rather than spending unlimited effort on minor polish.
- Do not fabricate token, time, or tool-call savings. Record exact usage only when the environment exposes reliable measurements.

If mandatory checks still fail after the default correction budget, stop that task, mark it BLOCKED, explain the remaining issue and risk, and ask the user how to proceed. Do not silently exceed the budget. A user may explicitly approve a revised budget or scope. Never use the budget as a reason to leave a critical issue unreported.

## 7. Stop conditions

Stop implementation and report the blocker when:

- A required dependency or foundation task fails.
- A material unknown requires the user's decision.
- Work would exceed the approved scope or materially change architecture, data, permissions, security, or business behavior.
- A P0/P1 failure cannot be safely resolved.
- The correction budget is exhausted and required checks still fail.
- Verification tools or environments are unavailable for a mandatory check.

Do not claim completion while required work is BLOCKED or NOT VERIFIED.

## 8. Final integration and report

After all task gates pass:

1. Run the planned cross-task integration and regression checks.
2. Verify the complete important user workflows, not only isolated pages.
3. Recheck responsive behavior across relevant page types and shared components.
4. Confirm earlier task gates remain valid after later changes.
5. Record all PASS, FAIL, and NOT VERIFIED results with evidence.
6. Report completed tasks, verification results, correction rounds used, remaining issues, and blockers.
7. Report time, tokens, or tool usage only when reliable measurements are available.

A set of individually passing tasks does not prove the whole product works. Final integration verification is mandatory for substantial multi-part work.
