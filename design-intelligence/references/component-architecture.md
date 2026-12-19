# Component Architecture

## Principle

ONE DESIGN SYSTEM → REUSABLE COMPONENTS → MINIMAL PAGE-SPECIFIC STYLING.

Build and reuse shared components before creating page-specific ones. Apply the same ownership principle whether the project uses CSS, native styles, a component framework, or another UI technology.

## Component Registry

Maintain a registry with these fields for each shared component:

- Name and purpose.
- Variants.
- Supported states.
- Accessibility requirements.
- Responsive behavior.
- Style or code owner.
- Where it is used (Page Usage Map).
- Known limitations, if any.

## Page Usage Map

For each page or screen, list:

- Components used.
- Page-specific styles or logic, if any.
- Why page-specific treatment is needed.
- Any repeated pattern that may belong in a shared component.

## Rules

- Inspect the registry and existing project before creating a component.
- Reuse an existing component when it fits the task and user needs.
- Create a new component only when no existing component fits.
- Avoid duplicate styles, repeated logic, and conflicting overrides.
- Avoid large unnecessary style or component bundles.
- Remove unused rules only when safe and verified.
- Minimize client-side work where it is relevant to the platform.
- Do not force CSS, DOM, JavaScript, or web-specific practices onto native or non-web interfaces.

## Think before creating

Before adding a component, abstraction, file, dependency, or new pattern, ask:

- Can the existing project already do this?
- Is there a simpler way to meet the same requirement?
- Can an existing component or pattern be extended safely instead of adding another one?
- Does the proposed abstraction solve a real repeated need, or does it add complexity without enough value?

Choose the simplest effective structure that meets the requirements. Do not create abstractions only to reduce a few lines of code, and do not force reuse when it makes unrelated features harder to maintain. Consider clarity, accessibility, performance, security, and long-term ownership. Explain meaningful trade-offs in the plan; keep routine checks brief.

## Ownership

- Give each shared component a clear owner for its structure, behavior, and styling.
- Keep shared design tokens in one authoritative location.
- Keep page-specific styles limited and justified.
- Follow the project's existing framework and architecture.

## What to report

Where measurable and relevant, report:

- Duplicate component or pattern count.
- Style or bundle size.
- Number of overrides.
- Unused styles or code.
- Pages using each shared component.

Do not invent counts. If the project does not provide enough evidence, mark the value NOT VERIFIED.

## Approval and refactoring

- Inspect and plan before changing shared components.
- Do not implement a refactor or modify project files until the authorized owner explicitly approves the plan.
- Do not rebuild a working component only to match a new visual preference.
- Preserve business logic, security, permissions, and existing behavior unless an approved change explicitly includes them.

## Reference-informed component selection

When a new component or combination is genuinely needed, consult `design-reference-intelligence.md` where useful. Compare options against the existing project system, user task, platform, accessibility, responsive behavior, states, performance, maintenance, and licence. Record provenance. A reference is evidence for a proposal, not permission to copy a restricted design or implement without approval.
