# Design System Discovery and Creation

## First step: inspect what exists

Before creating anything, check whether a design system already exists.

Look for:

- CSS token files (colors, spacing, typography).
- Component libraries or partials.
- Framework or platform theme configuration files.
- Design documentation.
- Reusable UI helpers.
- Component showcase pages.

## If a design system exists

1. Record the current system before changing it: tokens, components, and page usage.
2. Audit it. List its tokens and components.
3. Build a Component Registry of all existing components.
4. Build a Page Usage Map showing which pages use each component.
5. Check the registry before creating a new component to prevent duplication.
6. Map components to actual usage.
7. Identify inconsistent styles and duplicate rules.
8. Reuse existing approved decisions.
9. Improve only where justified with evidence.
10. Do not create a second design system.

## If no design system exists

Build one in this order:

1. Understand the business and users (business-discovery.md).
2. Propose a visual identity.
3. Define color palette and semantic colors.
4. Define typography, sizes, and font weights.
5. Define spacing and layout rules.
6. Define shapes, borders, shadows, and elevation.
7. Define iconography.
8. Define motion language (motion-and-animation.md).
9. Define reusable components (component-architecture.md).
10. Design the application shell.
11. Design navigation and responsive navigation.
12. Design dashboard foundations.
13. Define page-layout patterns (page-layouts.md).
14. Create a component showcase with realistic data.
15. Present the system for approval before implementation.

## Token rules

- Get owner approval before creating or changing design tokens.
- Name tokens by purpose, not by value (e.g. `color-danger`, not `color-red`).
- Separate primitive tokens from semantic tokens.
- Keep one source of truth for each token.
- Do not duplicate token definitions across files.
- Do not create duplicate tokens.

## Component rules

- Build a Component Registry before adding components.
- Build a Page Usage Map showing which pages use each component.
- Check the registry before creating a new component to prevent duplication.
- Do not create duplicate components.
- Do not create duplicate CSS.

## Branding rules

- Preserve existing approved branding.
- Reuse existing approved branding whenever possible.
- Do not replace brand colors or typography without approval.
- If the brand is weak or missing, propose options and get approval.

## Proposing vs implementing

- First propose the design system to the owner.
- Show tokens, components, and the showcase.
- Get approval before implementation.
- Do not implement until approval is given.

## Preserve existing design system

- Preserve the existing design system whenever possible.
- Do not force a new visual identity on an existing project.
- Improve only where justified with evidence.

## Component showcase

- Use realistic business data, not lorem ipsum.
- Show all states (component-states.md).
- Show responsive behavior.
- Show the showcase to the owner before implementation.

## Reference discovery

When choosing or combining patterns and components, use `design-reference-intelligence.md`. Prefer official and maintained sources, compare alternatives against the product's users and constraints, and record source, URL, version, licence, and date checked. Use the optional local reference library when the project has one. Do not treat inspiration as permission to copy restricted work or as automatic approval.
