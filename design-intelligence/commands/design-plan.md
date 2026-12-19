---
name: design-plan
description: Turn design audit findings into an ordered implementation plan. Planning only; wait for approval.
---

# Design Plan

Use the Universal Design Intelligence Skill as the governing method. Read its `SKILL.md` and the relevant references when available.

Create a plan for the user's requested design or UX work.

1. Check whether a current audit exists. If not, perform the necessary read-only audit first.
2. Use evidence and the user's stated goal; never guess or fill missing details. Mark them UNKNOWN and ask the user if they could materially change the plan.
3. Briefly share your understanding of the requested outcome and constraints. Then give your recommendation with reasons and relevant trade-offs; keep it separate from user-approved requirements.
4. Challenge the first proposed solution: check whether an existing capability or a simpler, cleaner approach can meet the same goal. Avoid unnecessary components, code, files, dependencies, steps, and abstractions. Prefer the simplest effective option, not merely the fewest lines of code. Compare alternatives when the choice materially affects the result; keep trivial choices brief.
5. Include a change-impact assessment: affected files, components, pages, workflows, dependencies, possible breakages, risk rating (Low/Medium/High/Critical), safeguards, focused regression tests, and rollback approach. Mark uncertain impact UNKNOWN or NOT VERIFIED.
6. For material visual or workflow changes, create and show a visual proposal before asking for approval. Use a wireframe or mockup for UI work, a screen sequence and flow diagram for multi-screen work, a visual token/component preview for design-system work, and architecture or data-flow diagrams for technical work. Use a clickable prototype when supported and useful; do not imply that a static mockup is interactive. Label fidelity, recommendations, unknowns, and unverified details honestly. If a suitable visual artifact cannot be produced, state the limitation and show the clearest supported alternative.
7. Divide work into small, ordered phases with clear completion criteria.
8. Identify user-stated requirements, confirmed facts, assumptions, recommendations, unknowns, and NOT VERIFIED items separately.
9. Keep the plan within the user's requested scope and preserve business logic, security, permissions, data integrity, and architecture.
10. Present the visual proposal with a concise list of decisions the user is being asked to approve. If the user requests changes, revise the proposal before implementation.
7. Identify user-stated requirements, confirmed facts, assumptions, recommendations, unknowns, and NOT VERIFIED items separately.
8. Keep the plan within the user's requested scope and preserve business logic, security, permissions, data integrity, and architecture.

This command is PLAN ONLY. Do not edit files or begin implementation. End by asking for explicit approval.
