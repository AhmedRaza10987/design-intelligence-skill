# Greenfield Project Workflow

## Purpose

Use this workflow when the user wants to create a new product and the project folder is empty, or when there is no usable application foundation yet.

Do not behave as if an existing application, backend, database, design system, component library, or business workflow already exists. Confirm what is actually present before deciding that the project is empty.

This workflow is part of the universal core. Follow the project's actual platform, tools, architecture, security requirements, and any applicable project adapter.

## Starting-point check

First inspect the folder and available project context:

- List files and folders, including hidden configuration where accessible.
- Read any brief, notes, product requirements, design files, brand assets, and user-provided documents.
- Check repository status, existing code, configuration, dependencies, and available tooling.
- Identify whether this is truly empty, a partial starter, or an existing project with little visible code.
- Record what exists and what is absent. Do not overwrite or replace existing work merely because the folder looks incomplete.

If the user says the project is starting from scratch but useful files already exist, explain what was found and adapt the workflow rather than discarding it.

## Default workflow

The default is design-first, but implementation scope is the user's choice. The skill must support design work on its own and optionally build the frontend, backend, or complete product.

AUDIT STARTING POINT → PRODUCT DISCOVERY → PRODUCT PLAN → BUILD SCOPE DECISION → EXPERIENCE DESIGN → DESIGN APPROVAL → (OPTIONAL IMPLEMENTATION) → VERIFY

During discovery, identify backend, data, security, legal, integration, and platform constraints even when the user wants design only. This keeps the design feasible without forcing backend implementation. The sequence is flexible when a confirmed dependency requires it; explain the reason and get approval for material changes.

## Choose the delivery scope

Before detailed design planning, establish what the user wants delivered. Inspect the project and supplied material first; do not ask the user to choose work that is already clearly decided.

Supported scopes:

1. **Design only** — product definition, user journeys, visual direction, design system, screen designs/wireframes, interaction states, responsive behavior, component specifications, and design handoff. Do not build application code, frontend, or backend.
2. **Design + frontend** — deliver the approved design and implement the interface. Use clearly labelled mock data or agreed API contracts where a real backend is not part of the scope. Do not create backend services or imply mock operations are real.
3. **Design + frontend + backend** — deliver the approved experience and implement the complete product, including backend services, data, authentication, integrations, and deployment work where required and approved.
4. **Design for an existing backend** — inspect the existing API, data model, permissions, and real capabilities, then design the interface around those constraints. Backend changes are out of scope unless separately approved.

If scope is not clear and it materially changes the deliverable, ask the user. Recommend the smallest scope that meets the stated goal and explain meaningful trade-offs. A recommendation is not a decision: wait for the user's choice. The user may also define a different scope.

The selected delivery scope decides whether backend implementation is included. It does not turn the UX data contract into a backend architecture plan: define the interface's data and action needs in `ux-data-contracts.md`, and handle backend engineering as a separate, explicitly approved implementation concern.

Do not assume backend development is required just because this workflow can support it. Do not assume frontend or backend implementation is wanted because the user asked for design. The selected scope controls which implementation phases run.

Even in design-only work, inspect known technical constraints and flag feasibility questions. This is discovery and design planning, not permission to change code or infrastructure.

## Continue the workflow

- Product definition, user journeys, experience design, and design approval: `greenfield-product-design.md`.
- Technical foundation, approved frontend/backend stages, integration, and verification: `greenfield-implementation.md`.
- Interface information and action requirements before frontend work: `ux-data-contracts.md`.

Load only the next reference required by the user's selected scope. Do not load implementation guidance for design-only work.

## Rules that always apply

- Inspect before asking questions or creating files.
- Do not guess requirements, technology choices, data, or business rules.
- Keep recommendations separate from confirmed decisions.
- Do not create files, install dependencies, or change project settings before the required approval.
- Prefer the simplest effective architecture that meets confirmed needs.
- Preserve security, privacy, permissions, and data integrity.
- Use project adapters only when they apply; universal core rules remain in force.
- Report evidence honestly and use NOT VERIFIED when a check was not performed.
