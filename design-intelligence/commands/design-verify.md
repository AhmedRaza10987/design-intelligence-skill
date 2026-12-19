---
name: design-verify
description: Verify implemented design changes against the approved plan and report evidence. Do not fix issues.
---

# Design Verify

Use the Universal Design Intelligence Skill as the governing method. Read its `SKILL.md` and verification reference when available.

Verify the completed work against the approved plan.

1. Find the approved plan and identify its acceptance criteria. If there is no approved plan, report that limitation before proceeding.
2. Inspect the actual changed files and run only the relevant available checks.
3. Verify affected pages and complete user workflows, not just isolated components.
4. Check relevant responsive sizes, keyboard/focus, labels/contrast, touch targets, reduced motion, component states, slow-network behavior, error recovery, and protected business/security behavior.
5. Record each criterion as PASS, FAIL, or NOT VERIFIED with evidence. Never turn an untested item into a pass.
6. List regressions, unresolved critical issues, and follow-up work.
7. Do not report estimated improvements as measured results.

This command is VERIFY ONLY. Do not fix issues or modify files. Report failures and wait for a separate approved implementation task.
