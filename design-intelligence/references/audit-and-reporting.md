# Audit and Reporting

## Audit scope

Choose the areas that apply to the task. Do not claim to have audited areas that were not inspected.

- Business, users, roles, and workflows.
- Existing design system and brand rules.
- Components, states, and reuse.
- Page purpose, layout, and navigation.
- Workflow friction and task completion.
- UX and content clarity.
- Accessibility and responsive behavior.
- Motion and interaction feedback.
- Performance and constrained environments.
- Reliability, failure, and recovery.
- Security, permissions, and protected business behavior.

## Understanding and recommendation

For a material audit or plan, include a short **Understanding** section that restates the user's goal and scope using confirmed information. Then provide **Recommendations** with a reason and relevant trade-offs.

Keep these categories separate:
- User-stated requirements.
- Facts confirmed by project evidence.
- Agent interpretation or assumptions.
- Agent recommendations.
- Unknowns requiring the user's answer.

Never fill gaps with guesses. Mark missing information UNKNOWN. Ask only when it could materially change the audit conclusion or plan; otherwise leave it unspecified. A recommendation is not an approved requirement and must not be implemented without the required approval.

## Audit format

Every audit should include:

- Scope and pages or workflows inspected.
- Page purpose, user, role, and main task.
- Sources inspected and evidence collected.
- Confirmed facts, assumptions, unknowns, and items to verify.
- What works correctly.
- Problems, location, and evidence.
- Severity and user/business impact.
- Existing components reused and possible additions.
- Design-system and CSS impact, where applicable.
- Performance and accessibility impact.
- Security, data, and business risks.
- Protected behavior that must not change.
- Tests performed and their results.
- Items not checked.

## Evidence quality

Use direct observations, project files, test output, measurements, or reliable source material. Explain where each important claim came from.

Do not treat a design principle, assumption, screenshot, or visual impression as proof of a runtime behavior. Do not invent click counts, performance values, user feedback, or test results.

## Severity levels

- P0 — Critical business, security, data, or task failure.
- P1 — Serious main-workflow, accessibility, or reliability failure.
- P2 — Noticeable friction, usability, or performance problem.
- P3 — Minor improvement or visual polish.

## Plan format

A plan must include:

- Goal and expected outcome.
- Affected files, pages, components, or workflows.
- Existing components and rules to reuse.
- Proposed changes.
- Behavior and areas that will remain unchanged.
- Risks and dependencies.
- Tests and verification method.
- Rollback considerations.
- Approval status.

## Approval rule

- Stop after presenting the plan and wait for explicit approval from the authorized owner before making any implementation change or modifying project files.
- This rule applies to local projects, external applications, prototypes, and documentation.
- Permission to inspect, audit, or plan is not permission to implement.
- If approval is unclear or the requested scope changes, stop and ask before proceeding.
- Never bypass project access controls or security review.

## Reporting rules

- Record evidence for every finding.
- Separate confirmed facts from assumptions and recommendations.
- Do not invent measurements or test results.
- Label performance claims as Measured, Calculated, Estimated, or NOT VERIFIED.
- Mark anything not checked as NOT VERIFIED.
- Critical unresolved failures block completion.
