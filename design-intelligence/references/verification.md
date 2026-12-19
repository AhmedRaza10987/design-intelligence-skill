# Verification

Verification must cover both individual pages and the complete tasks people perform across the product. A visually correct page does not prove that its workflow works.

## Mandatory per-page checklist

For every affected page or screen, check what applies:

1. Design-system and brand compliance.
2. Component reuse and registry accuracy.
3. Duplicate styles or logic.
4. Visual hierarchy and content clarity.
5. Alignment, spacing, and responsive behavior.
6. Main page task and interactions.
7. Relevant component states.
8. Desktop or large-screen layout.
9. Tablet layout.
10. Narrow mobile layout (include 375px where relevant).
11. Keyboard access and focus.
12. Screen-reader names, roles, and feedback.
13. Touch target size and spacing.
14. Text and interface contrast.
15. Motion and reduced-motion behavior.
16. Performance on target devices.
17. Slow or unstable network behavior.
18. Error, empty, loading, and recovery behavior.
19. Business logic and data preservation.
20. Security, access, and permissions.
21. Evidence and test results.

## Complete workflow checklist

For each important user task, verify:

1. The correct user role can find and start the task.
2. The starting data and default values are correct.
3. Required fields, instructions, and validation are clear.
4. The normal successful path completes correctly.
5. Permission and confirmation safeguards remain in place.
6. Invalid, missing, or conflicting input is handled safely.
7. Loading and waiting states are clear and do not invite duplicate actions.
8. Network loss, timeout, and server failure are handled safely.
9. User input is preserved when recovery is possible.
10. Retry behavior cannot create duplicate or unsafe operations.
11. The final status matches the confirmed system result.
12. Related pages, records, notifications, and history remain consistent.
13. The task works on the supported devices and input methods.
14. The task can be completed by the intended users without unexplained help.
15. Any interruption, cancellation, or return path behaves safely.

Adapt the checklist to the real workflow. Do not invent steps that the product does not have.

## Evidence record

For each checked item, record:

- Page or workflow.
- What was checked.
- Test method (automated, manual, device, browser, or other tool).
- Environment and conditions.
- Result: PASS, FAIL, or NOT VERIFIED.
- Evidence or test reference.
- Notes, issue, and follow-up.

## Rules

- Never mark something as passed without checking it.
- Use NOT VERIFIED when a test cannot be performed.
- One page passing does not mean the whole application passes.
- One successful happy-path test does not verify failure recovery.
- Critical unresolved failures block completion.
- Do not claim accessibility, security, or performance compliance from a partial check.
- Preserve evidence so another person can understand what was tested.
