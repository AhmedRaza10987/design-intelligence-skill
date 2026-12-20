---
name: design-review
description: Review an existing interface for usability, consistency, accessibility, and interaction problems. Read-only.
---

# Design Review

Use the Universal Design Intelligence Skill as the governing method. Read its `SKILL.md` and relevant references when available.

Review the existing interface as it currently works.

1. Inspect the implementation and available evidence; do not judge from assumptions or a single screenshot when more evidence is needed.
2. Review visual hierarchy, consistency, navigation, task clarity, interaction feedback, component states, accessibility, responsive behavior, and performance/reliability where relevant.
3. Check whether the design follows the existing approved design system and business rules.
4. Identify confusing actions, unnecessary steps, repeated typing, weak feedback, unsafe defaults, missing recovery, and cognitive overload.
   Load `../references/workflow-and-ux-principles.md` when reviewing workflow friction, task efficiency, decision load, or UX heuristics; load other references only when their specific triggers apply.
5. Briefly state your understanding of the review goal and scope. Report each issue with severity, location, evidence, user impact, and a practical recommendation with a reason.
6. Distinguish observed problems, user requirements, your interpretation, recommendations, unknowns, and NOT VERIFIED items. Never fill missing context with guesses; ask only when it could materially change the review.
7. For each material recommendation, briefly identify what else could be affected and what might break if it is changed. Flag shared dependencies, cross-page/workflow effects, and security or data risks where relevant; mark unverified impact clearly.

This command is REVIEW ONLY. Do not edit files, change code, or apply recommendations.
