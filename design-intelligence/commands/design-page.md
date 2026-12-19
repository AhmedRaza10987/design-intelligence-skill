---
name: design-page
description: Audit and plan one page or screen for better usability and visual clarity. No implementation.
---

# Design Page

Use the Universal Design Intelligence Skill as the governing method. Read its `SKILL.md` and only the references relevant to this page.

Audit and plan the requested page or screen.

1. Inspect the current page, shared shell, navigation, existing components, design tokens, and relevant business workflow. Reconstruct its likely visual structure from markup, CSS, JavaScript, and assets; do not require a screenshot. Use the code-to-visual and CSS-structure references when relevant.
2. Identify the page's main user, primary task, important information, actions, and error risks from evidence. Never guess missing requirements; mark them UNKNOWN and ask if they could change the page direction.
3. Briefly state your understanding of the page's goal and user needs, then share your recommended page direction with reasons. Keep recommendations separate from confirmed requirements.
4. Challenge the first layout and interaction idea: check whether existing components or patterns can meet the need, and whether a simpler, clearer approach would work. Avoid unnecessary elements, steps, components, and code. Do not remove useful information, safeguards, or accessibility to make the page look simpler.
5. Plan the page hierarchy, layout, content grouping, navigation, primary/secondary actions, and contextual feedback.
6. Reuse existing components and tokens. Record any genuinely missing component rather than silently duplicating one.
7. Include relevant empty, loading, error, success, disabled, read-only, and populated states; do not force irrelevant states.
8. Consider desktop, tablet, mobile, keyboard, touch, accessibility, reduced motion, low-end devices, and slow networks where applicable.
9. Show the proposed page as a visible wireframe or visual mockup before asking for approval. Include a clickable prototype only when the tools support it and the interactions need review. Show responsive layouts and important states where they affect the design. Label rough structure versus intended appearance, and mark unknowns rather than filling them in.
10. List affected files/areas, risks, tests, and rollback.
11. Explain briefly which layout, hierarchy, component placement, navigation, interactions, and responsive decisions the user is being asked to approve. If a suitable visual artifact cannot be produced, state the limitation and provide the best supported alternative.

This command is for one page/screen and is PLAN ONLY. Do not change files or implement the design. Ask for explicit approval after presenting the plan.
