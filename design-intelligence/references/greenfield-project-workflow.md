# Greenfield Project Workflow

## Purpose

Use this workflow when the user wants to create a new product and the project folder is empty, or when there is no usable application foundation yet.

Inspect what is actually present before deciding the project is empty. Do not assume an existing application, design system, component library, or workflow exists.

This workflow supports design-only, frontend, full-stack, and design-for-existing-backend scopes. For full-stack scopes, this skill governs product/UX, frontend implementation, and the UX data contract in `ux-data-contracts.md`. Backend architecture, persistence, authentication/authorization, and deployment defer to the project's engineering rules, backend skills, or applicable project adapter—not this UI/UX skill.

## Starting-point check

Inspect the folder and available project context:

- List files and folders, including hidden configuration where accessible.
- Read briefs, requirements, design files, brand assets, and user-provided documents.
- Check repository status, existing code, configuration, dependencies, and tooling.
- Identify whether this is empty, a partial starter, or an existing project with little visible code.
- Record what exists and what is absent. Do not overwrite existing work merely because the folder looks incomplete.

If useful files already exist, explain what was found and adapt the workflow.

## Default workflow

The default is design-first, but implementation scope is the user's choice. This skill supports design on its own and optional frontend implementation.

AUDIT STARTING POINT → PRODUCT DISCOVERY → PRODUCT PLAN → BUILD SCOPE DECISION → EXPERIENCE DESIGN → DESIGN APPROVAL → (OPTIONAL FRONTEND IMPLEMENTATION) → VERIFY

During discovery, identify relevant data, security, legal, integration, and platform constraints, including for design-only work. This informs feasibility without taking ownership of backend engineering. Explain and obtain approval for material sequence changes.

## Choose the delivery scope

Establish the requested deliverable before detailed design planning. Inspect supplied material first; do not ask the user to choose what is already decided.

1. **Design only** — product definition, journeys, visual direction, design system, screens/wireframes, interaction states, responsive behavior, component specifications, and handoff. Do not build application code.
2. **Design + frontend** — deliver the approved design and implement the interface. Use clearly labelled mock data or agreed API contracts when a real backend is outside scope. Do not create backend services or imply mock operations are real.
3. **Design + frontend + backend** — this skill governs product/UX, frontend implementation, and the UX data contract only. Backend architecture, persistence, authentication/authorization, and deployment defer to project engineering rules, backend skills, or the project adapter. This skill does not provide backend implementation guidance.
4. **Design for an existing backend** — inspect documented backend capabilities relevant to the interface and design around those constraints. Backend changes are outside this skill's scope unless governed and approved under project engineering rules.

If scope is unclear and materially changes the deliverable, ask the user. Recommend the smallest scope that meets the goal, explain trade-offs, and wait for the user's choice.

The UX data contract describes interface information and action needs, not backend architecture or implementation. See `ux-data-contracts.md`.

Do not assume frontend or backend implementation is wanted because the user asked for design. Even in design-only work, inspect known technical constraints and flag feasibility questions. Discovery and design planning do not authorize code or infrastructure changes.

## Continue the workflow

- Product definition, journeys, experience design, and design approval: `greenfield-product-design.md`.
- Approved UI/frontend planning, implementation, integration boundaries, and verification: `greenfield-implementation.md`.
- Interface information and action requirements before frontend work: `ux-data-contracts.md`.

Load only the next reference required by the selected scope. Do not load implementation guidance for design-only work.

## Rules that always apply

- Inspect before asking questions or creating files.
- Do not guess requirements, technology choices, data, or business rules.
- Keep recommendations separate from confirmed decisions.
- Do not create files, install dependencies, or change settings before required approval.
- Prefer the simplest effective solution that meets confirmed needs.
- Preserve security, privacy, permissions, and data integrity under applicable engineering rules.
- Use applicable project adapters; universal core rules remain in force.
- Report evidence honestly and use NOT VERIFIED when a check was not performed.
