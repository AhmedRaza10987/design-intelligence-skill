# Greenfield Product Discovery and Experience Design

This reference covers product discovery, product definition, experience design, and the design approval gate. It applies to every delivery scope, including design-only work.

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

## Final handover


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
