# Greenfield UI and Frontend Implementation

Load this reference only when the user's selected and approved scope includes frontend implementation. Technical discovery for design-only work does not authorize implementation.

For full-stack scopes, this skill governs UX, frontend implementation, and `ux-data-contracts.md`. Backend architecture, persistence, authentication/authorization, and deployment defer to project engineering rules, backend skills, or the project adapter. This reference does not define backend architecture or implementation.

## Phase 1 — Frontend foundation and dependency plan

Inspect the actual project and prepare a frontend plan that follows its existing platform and conventions.

Cover relevant UI/frontend concerns:

- Existing platform, framework, language, runtime, and supported versions; do not impose a stack.
- Application structure and UI module boundaries.
- Component composition, ownership, and reuse.
- State and interface data-flow needs.
- UX data contract and agreed API/mock-data boundaries.
- Loading, empty, populated, validation, error, success, offline, and retry states where relevant.
- Responsive behavior, accessibility, and interaction requirements.
- Frontend testing and verification approach.
- Performance on supported devices and networks.

Reuse the existing design system, components, architecture, and tools. Do not add frameworks, packages, or infrastructure without a demonstrated need. Identify frontend dependencies, affected areas, risks, safeguards, and rollback. Obtain approval for material decisions before implementation.

## UX data contract

Before frontend implementation, load `ux-data-contracts.md`. It defines what the interface needs to display and which actions and states it must support. It is not a database, backend architecture, authentication, or API implementation specification.

## Phase 2 — Build the frontend in approved stages

Run only when the selected scope includes frontend implementation.

After design and required UX data contracts are approved:

1. Establish only the necessary frontend foundation within existing project conventions.
2. Implement approved design tokens and reusable UI components, reusing existing ones where possible.
3. Build the application shell and navigation.
4. Implement screens in user-journey and dependency order.
5. Connect screens to agreed API contracts or clearly identified temporary mock data.
6. Implement relevant interaction, validation, and component states.
7. Check responsive behavior, accessibility, and performance as work progresses.

Keep mock data separate from real services. Never imply a mock operation is connected to a real backend. Preserve approved design and scope.

Use the standard approval workflow for material changes. Verify each meaningful stage before building further on it.

## Phase 3 — Frontend integration and verification

Verify the frontend against the approved product definition, design, UX data contract, and user workflows.

Check:

- Complete user journeys from the user's point of view.
- Interface behavior against agreed API contracts or mock-data boundaries.
- Loading, empty, populated, validation, success-after-confirmation, error, offline, and retry behavior where applicable.
- Responsive layouts and accessibility.
- Performance on supported devices and networks.
- Presentation of permission-dependent or consequential actions based on confirmed interface requirements.
- Clear distinction between implemented, mocked, unavailable, and unconnected behavior.

Use the verification reference. Test dependent workflows, not only the new screen or happy path. Mark unavailable checks NOT VERIFIED. Critical unresolved failures block completion.

Do not claim backend integration, persistence, authentication, deployment, or full-stack behavior unless governed by project engineering rules and independently verified.
