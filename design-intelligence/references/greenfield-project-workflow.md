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

Do not assume backend development is required just because this workflow can support it. Do not assume frontend or backend implementation is wanted because the user asked for design. The selected scope controls which implementation phases run.

Even in design-only work, inspect known technical constraints and flag feasibility questions. This is discovery and design planning, not permission to change code or infrastructure.

## Phase 1 — Understand the product

Use `business-discovery.md` and inspect all supplied material before asking questions.

Understand, where relevant:

- What problem the product solves and for whom.
- Business model, goals, success measures, and priorities.
- User types, roles, permissions, experience levels, and environments.
- Main user journeys and tasks.
- Required features and what is explicitly out of scope.
- Devices, platforms, languages, localization, and accessibility needs.
- Network conditions, performance expectations, and offline needs.
- Known integrations, data sensitivity, security, privacy, and regulatory constraints.
- Technical preferences or restrictions already stated by the user.

Separate confirmed requirements, evidence, recommendations, assumptions, and unknowns. Ask only questions whose answers could materially change scope, safety, architecture, or design. Never invent missing product requirements.

## Phase 2 — Define the product before designing screens

Prepare a concise product definition:

- Product summary and target users.
- User roles and their permissions, if known.
- Core problems and user journeys.
- Feature scope, grouped by priority.
- Important business rules and edge cases.
- External systems and integrations.
- Success measures, where supplied or agreed.
- Open questions and decisions still needed.

Show the user what you understood and recommend a sensible scope. Identify the simplest effective product structure; do not add features, roles, or complexity without a reason.

For a substantial product, show a journey or workflow diagram. Do not present recommendations as approved requirements.

## Phase 3 — Design the experience

This phase applies to every scope, including design-only work. The approved design is a valid final deliverable; implementation is optional and depends on the user's selected scope.

Use `design-system.md`, `page-layouts.md`, `component-architecture.md`, and other relevant references.

Create a design proposal that may include:

1. Brand and visual direction, based on existing assets or user-approved choices.
2. Color palette and semantic color roles.
3. Typography, spacing, shape, elevation, icon, and motion rules.
4. Navigation and application shell.
5. Screen list and page purpose.
6. Key user journeys and screen-to-screen flow.
7. Representative screen wireframes or visual mockups.
8. Important interaction states, including loading, empty, error, success, and offline states where relevant.
9. Responsive layouts for relevant devices.
10. Reusable component plan and component showcase.

Do not design every screen in isolation. Make the overall navigation, shared patterns, and complete user journeys understandable. Use realistic content where product facts are known; label placeholder content clearly.

Use the visual-first planning rules in SKILL.md. A wireframe is not a finished design, and a mockup does not prove that an implementation works.

## Phase 4 — Design approval gate

Present the product definition and design proposal. Ask the authorized owner to approve or request changes to the relevant decisions, including:

- Product scope and main journeys.
- Navigation and screen structure.
- Visual direction and design system.
- Important interactions and states.
- Responsive direction and accessibility needs.

Revise the proposal when requested. Do not start substantial implementation until explicit approval is received.

Approval of the design does not automatically approve technical architecture, backend behavior, data handling, security decisions, or implementation details.

## Phase 5 — Technical foundation and dependency plan

Run this phase at the level required by the selected scope. For design-only work, inspect the available technical context and record feasibility constraints and unknowns; do not produce an implementation architecture beyond what is needed to make responsible design decisions. For frontend or full-product work, prepare the relevant technical plan before coding.

Before coding, inspect the actual environment and prepare a technical plan appropriate to the product.

Cover the relevant items:

- Platform, framework, language, runtime, and supported versions.
- Application structure and module boundaries.
- State and data-flow approach.
- API and integration boundaries.
- Data entities and relationships.
- Authentication, authorization, roles, and session handling.
- Security, privacy, validation, and audit requirements.
- Error handling, retries, and reliability.
- Testing strategy and deployment environment.
- Performance and device/network constraints.

Identify which decisions must be settled before frontend work and which can safely wait. Define frontend/backend contracts early enough to prevent incompatible implementations. Do not add frameworks, packages, services, or infrastructure without a demonstrated need.

Show dependencies, affected areas, risks, safeguards, and rollback where appropriate. Get approval for material architecture decisions before implementing them.

## UX data contract boundary

Before frontend implementation, define the **UX data contract** for each important screen or workflow. This is the interface's statement of what information and operations it needs—not a decision about how the backend must be built.

Where relevant, record:

- **Data fields:** field name, user-facing meaning, type or format when known, source of truth, and whether it is required, optional, nullable, or unavailable.
- **Display and validation rules:** formatting, allowed values, dependencies, limits, and validation feedback. Distinguish immediate client-side guidance from authoritative server-side validation; never assume the client can enforce business rules securely.
- **Data availability:** when data is loaded, freshness expectations, empty and partial results, and what the interface can show while data is unavailable.
- **Collection behavior:** filtering, sorting, search, pagination or incremental loading, and expected result-size behavior where relevant.
- **Timing and connectivity:** expected response-time needs, slow or interrupted requests, offline read needs, and which actions must remain unavailable without a confirmed connection.
- **User actions:** action name, required inputs, role or permission needs, preconditions, confirmation needs, expected result, and recoverable failure states.
- **State transitions:** loading, empty, populated, validation error, server error, success after confirmation, stale data, and retry behavior where applicable.

For each item, label it as confirmed by an inspected API or project document, agreed as a proposed UX requirement, assumed for discussion, or UNKNOWN / NOT VERIFIED. Do not invent fields, business rules, permission behavior, response-time guarantees, or offline capabilities.

For an existing backend, inspect its actual API documentation, schemas, permissions, and observed behavior before treating a capability as available. If evidence is missing, record the gap and design a safe unresolved state rather than pretending the capability exists.

The UX data contract does **not** prescribe database tables, storage technology, server architecture, endpoint implementation, authentication design, security controls, or transaction handling. Those are engineering decisions governed by the project's architecture, security rules, and applicable adapter. The backend team decides how to satisfy the agreed contract safely; the UX team explains what the interface needs and how it should behave.

Keep the contract small and task-focused. Do not create a separate document when an existing API specification, feature brief, or project contract already captures the same information. Update it only through the normal approved workflow.

## Phase 6 — Build the frontend in approved stages

Run this phase only when the selected scope includes frontend implementation.

Once the design and required technical contracts are approved:

1. Establish only the necessary project foundation.
2. Implement the shared design tokens and reusable components.
3. Build the application shell and navigation.
4. Implement screens in user-journey order.
5. Connect screens to agreed API contracts or clearly identified temporary mock data.
6. Implement relevant interaction and component states.
7. Check responsive behavior, accessibility, and performance as work progresses.

Keep mock data visibly separate from real services. Never imply that a mock operation is connected to a real backend. Preserve the approved design and do not silently change product scope.

Use the standard approval workflow for material changes. Verify each meaningful stage before building further on top of it.

## Phase 7 — Plan and build the backend

Run this phase only when the selected scope includes backend implementation or the user separately approves backend changes. For design-only, frontend-only, and design-for-existing-backend scopes, do not build a new backend.

Use the approved product requirements and frontend/API contracts to plan the backend.

Where relevant, define:

- Data model, relationships, constraints, and migrations.
- API endpoints, request/response formats, and validation.
- Authentication and authorization.
- Business rules and transaction boundaries.
- Security and privacy controls.
- Logging, monitoring, audit trails, and error handling.
- Background jobs, integrations, and notifications.
- Backup, recovery, and deployment needs.
- Automated tests and data integrity checks.

Review how backend decisions affect the approved user journeys and interface. If a technical constraint requires a design change, return to the design approval gate for the affected decision.

Get explicit approval of the backend plan before implementing it. Then implement in small, testable stages. Do not claim that a feature works until the real backend behavior has been verified.

## Phase 8 — Integrate and verify the complete product

Run full frontend/backend integration only when both are in scope. For design-only work, verify the design deliverables against the approved brief, journeys, responsive requirements, and accessibility expectations. For frontend-only work, verify the implemented interface and clearly report mocked or unconnected behavior. For design against an existing backend, verify the design against inspected API and permission evidence; do not claim live integration unless it was tested.

Connect the real frontend and backend. Replace temporary mock behavior only when the corresponding real service is ready and tested.

Verify:

- Complete user journeys from the user's point of view.
- API contracts and validation.
- Authentication, permissions, and role boundaries.
- Data integrity and failure handling.
- Loading, empty, success, error, offline, and retry behavior where applicable.
- Responsive layouts and accessibility.
- Performance on the supported devices and network conditions.
- Security-sensitive and destructive operations.
- Deployment and recovery behavior where in scope.

Use the verification reference. Test dependent workflows, not only the newly added feature or happy path. Mark unavailable checks as NOT VERIFIED. Critical unresolved failures block completion.

## Phase 9 — Final handover

Tailor the handover to the selected scope. A design-only handover should include the approved product definition, design system, screens, journeys, component/state specifications, responsive and accessibility notes, open technical constraints, and implementation-ready design references. Do not report unbuilt frontend or backend work as incomplete when it was outside the agreed scope.

Provide a concise report containing:

- What was built.
- Which approved requirements are complete.
- What was tested and the evidence.
- What remains incomplete or NOT VERIFIED.
- Known risks and limitations.
- Required setup, configuration, or deployment steps.
- Any decisions or follow-up work requiring the owner's attention.

Do not claim production readiness, security, compatibility, or performance without evidence.

## When the order must change

Design-first does not mean ignoring technical reality. Adjust the sequence when evidence shows a dependency:

- A payment, financial, medical, identity, or other high-impact workflow may require early data, security, compliance, and transaction design.
- A product built around an existing API must inspect that API before finalizing dependent screens.
- A hardware-dependent or platform-specific product must validate platform capabilities early.
- A prototype may use clearly labelled mock data when the user approves that approach and no real operation is implied.

In these cases, investigate and plan the constraint early. Keep the user-facing experience design-led, but do not build a frontend on assumptions that the backend cannot support.

## Rules that always apply

- Follow AUDIT → PLAN → APPROVAL → IMPLEMENT → VERIFY.
- Inspect before asking questions or creating files.
- Do not guess requirements, technology choices, data, or business rules.
- Keep recommendations separate from confirmed decisions.
- Do not create files, install dependencies, or change project settings before the required approval.
- Prefer the simplest effective architecture that meets confirmed needs.
- Preserve security, privacy, permissions, and data integrity.
- Use project adapters only when they apply; universal core rules remain in force.
- Report evidence honestly and use NOT VERIFIED when a check was not performed.
