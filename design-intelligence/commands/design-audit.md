---
name: design-audit
description: Audit an existing interface, design system, or user workflow. Read-only: do not change files.
---

# Design Audit

Use the Universal Design Intelligence Skill as the governing method. Read its `SKILL.md` first when available, then load only the references needed for this audit.

Audit the user's requested interface, design system, page, or workflow.

1. Inspect the real project, relevant documentation, existing design tokens/components, and source files before asking questions. Reconstruct the likely page structure from HTML/templates, CSS, JavaScript, and assets; a screenshot is not required. Use the code-to-visual and CSS-structure references when relevant. A running UI or screenshot is optional confirmation.
2. Identify the users, roles, business goal, primary task, device, and constraints from available evidence. Never guess missing details; mark them UNKNOWN and ask only when they could materially change the audit.
3. Briefly state your understanding of the user's goal and scope, then share your recommended priorities with reasons. Keep recommendations separate from confirmed requirements.
4. Check usability, visual hierarchy, navigation, interaction states, accessibility, responsive behavior, performance, reliability, and business/security safeguards where relevant.
   Load `../references/workflow-and-ux-principles.md` when reviewing workflow friction, task efficiency, decision load, or UX heuristics; load other references only when their specific triggers apply.
5. Separate user-stated requirements, confirmed facts, assumptions, recommendations, unknowns, and NOT VERIFIED checks.
6. Report findings by severity (P0–P3), with evidence, user impact, and affected area.
7. Assess the risks of likely changes: map affected files, shared components, pages, workflows, dependencies, and integrations; identify what could break; rate each material change Low, Medium, High, or Critical; and name safeguards and regression checks. Mark uncertain impact UNKNOWN or NOT VERIFIED.
8. Finish with a short list of recommended priorities.

This command is AUDIT ONLY. Do not edit files, change code, redesign screens, or implement fixes. Do not claim a check passed without evidence.
