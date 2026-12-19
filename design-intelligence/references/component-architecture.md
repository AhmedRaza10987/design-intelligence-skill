# Component Architecture

## Principle

ONE DESIGN SYSTEM → REUSABLE COMPONENTS → MINIMAL PAGE-SPECIFIC CSS.

Build reusable components before creating page-specific ones.

## Component Registry

Maintain a registry with these fields for each component:

- Name.
- Purpose.
- Variants.
- States supported.
- Accessibility requirements.
- Responsive behavior.
- CSS owner.
- Where it is used (Page Usage Map).

## Page Usage Map

For each page, list:

- Components used.
- Page-specific CSS (if any).
- Justification for page-specific CSS.

## Rules

- Inspect the registry before creating a new component.
- Reuse an existing component when it fits.
- Create a new component only when no existing one fits.
- Avoid duplicate CSS.
- Avoid repeated components.
- Avoid large unnecessary stylesheets.
- Avoid conflicting overrides.
- Remove unused rules when safe.
- Minimize JavaScript.

## CSS ownership

- Each component owns its own CSS.
- Page-specific CSS needs a clear justification.
- Shared tokens live in one place.
- Do not scatter token values across files.

## What to report

Where measurable, report:

- Duplication count.
- CSS size.
- Number of overrides.
- Unused styles.

## When not to refactor

- Do not refactor components without approval on an external project.
- Do not rebuild a working component just to match a new style.
- Preserve business logic and behavior.