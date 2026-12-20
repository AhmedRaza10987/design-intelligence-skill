# Greenfield Technical Planning and Implementation

Load this reference only for stages included in the user's selected and approved delivery scope. Technical discovery may identify constraints for design-only work, but it does not authorize implementation.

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

## UX data contract

Before frontend implementation, load `ux-data-contracts.md`. It defines interface needs and must not be treated as backend architecture or an implementation specification.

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

## When the order must change


Design-first does not mean ignoring technical reality. Adjust the sequence when evidence shows a dependency:

- A payment, financial, medical, identity, or other high-impact workflow may require early data, security, compliance, and transaction design.
- A product built around an existing API must inspect that API before finalizing dependent screens.
- A hardware-dependent or platform-specific product must validate platform capabilities early.
- A prototype may use clearly labelled mock data when the user approves that approach and no real operation is implied.

In these cases, investigate and plan the constraint early. Keep the user-facing experience design-led, but do not build a frontend on assumptions that the backend cannot support.
