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

## Solution quality check

Before recommending a substantial design or UX solution, challenge the first idea. Seek a simpler effective approach, reuse existing project capabilities, and avoid unnecessary code, dependencies, files, or steps. Ensure the solution remains clear, accessible, reliable, secure, and maintainable. For meaningful choices, compare realistic alternatives and explain trade-offs. For tiny or obvious changes, do this silently. A recommendation is never implementation approval.

## Change impact and risk assessment

An audit must assess both the problems found and the risks of changing the affected parts. Do not assume a change is safe because it looks small or is limited to one file.

For each material proposed change:

1. **Map the impact:** identify the files, shared components, pages, workflows, services, APIs, data, permissions, integrations, and user roles that may be affected. Include direct and indirect dependants where evidence allows.
2. **Trace dependencies:** inspect imports, callers, shared styles/tokens, contracts, events, database relationships, configuration, and other connections relevant to the change.
3. **Identify breakage scenarios:** explain what existing behavior could regress, including responsive layouts, accessibility, performance, security, data integrity, backward compatibility, and operational workflows where relevant.
4. **Rate risk:** use Low, Medium, High, or Critical. Explain the reason, likely impact, and confidence. Risk is based on potential impact and likelihood—not lines changed or file count.
5. **Name safeguards:** list focused regression tests, broader tests, backups or data checks, staged rollout, monitoring, and rollback steps where appropriate. Do not prescribe irrelevant safeguards.
6. **Mark uncertainty:** if dependency coverage or impact cannot be established, say UNKNOWN or NOT VERIFIED. Do not call an area safe merely because it was not inspected.

Use this compact report for each material change:

| Proposed change | Affected areas and dependencies | Possible breakage | Risk | Safeguard / verification | Confidence |
|---|---|---|---|---|---|

Risk guide:
- **Low:** narrow, reversible, well-understood impact with no critical dependency identified.
- **Medium:** multiple affected areas or plausible user-facing regression; focused regression checks are needed.
- **High:** shared or cross-workflow change, uncertain dependencies, sensitive data/security/permission impact, or difficult rollback.
- **Critical:** credible risk of severe security, data loss/corruption, financial, safety, or core-business failure. Stop and escalate before implementation.

Risk ratings are reasoned assessments, not guarantees. State the evidence and uncertainty behind them. If the proposed solution is not yet defined, assess the likely change areas at a high level and mark specifics UNKNOWN rather than inventing a precise impact map.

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

## Static and runtime evidence

Use these labels consistently:
- **INFERRED FROM CODE (UNRENDERED):** reconstructed from source without observing the running interface; AUDIT/PLAN only.
- **RUNTIME CONFIRMED:** directly observed in the running product; state environment and method.
- **NOT VERIFIED:** evidence is missing, uncertain, or the check could not be performed.

Separate static checks (lint, type checks, unit tests) from runtime visual and workflow checks. Static reconstruction, screenshots of design files, and mockups never count as runtime verification.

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
- A visual proposal appropriate to the work, with its fidelity and any unknowns clearly labeled; use a diagram for non-visual technical work.
- Behavior and areas that will remain unchanged.
- Change-impact assessment, including affected areas, dependencies, possible breakages, and risk level.
- Safeguards, regression tests, and verification method.
- Rollback considerations.
- Approval status.

## Visual proposal in the plan

For material UI, page, workflow, or design-system changes, include a visible proposal before asking for approval. Choose the artifact that fits the work:

- UI/page: wireframe or visual mockup; use a clickable prototype when supported and useful.
- Multi-screen workflow: screen sequence plus a flow diagram and representative layouts.
- Design system: visual token preview and representative components.
- Technical/non-visual change: architecture, sequence, data-flow, or process diagram.

Show the important structure, hierarchy, component placement, navigation, interactions, and relevant states. Include responsive views or before/after comparison when they affect the decision. Label the fidelity honestly (rough wireframe, visual mockup, or prototype), and mark unknowns and proposed choices clearly. A source-based reconstruction or text-only sketch is not a rendered mockup.

If the environment cannot create the appropriate artifact, state the limitation and provide the clearest supported alternative; do not pretend it is a rendered visual. The user must be able to understand what is proposed and what they are approving. Revise the visual proposal if the user requests changes.

The visual proposal is part of planning only. It is not implementation, approval, or verification. Keep the normal approval gate.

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
