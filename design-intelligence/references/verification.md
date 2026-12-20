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

## Optional verification tools

Use tools that are already available in the project or environment. First inspect the project configuration and available commands; do not assume a tool is installed.

| Tool type | Useful for | Important limit |
|---|---|---|
| Browser automation (for example, Playwright) | Real page behavior, responsive viewports, keyboard flows, and end-to-end tasks | A passing script covers only the scenarios it actually tests |
| Accessibility checks (for example, axe-core) | Finding common automated accessibility issues | Automated checks do not replace keyboard and screen-reader testing |
| Performance audits (for example, Lighthouse) | Lab measurements for loading, performance, and accessibility signals | Lab results are not the same as real-user performance |
| Browser developer tools | Console errors, network requests, layout, and runtime behavior | Results depend on the tested browser, device, and conditions |

If a suitable tool is missing, report the gap and use a safe manual method where possible. Do not install packages, add dependencies, change project configuration, or alter architecture just to run an optional check unless the owner approves that change.

Record the tool and version, test environment, viewport/device, network and CPU conditions where relevant, exact scenario, and result. Keep automated and manual findings distinct. A tool's green result is not proof that the whole product is correct.

## Change-impact regression checks

Use the audit's impact map to build a focused regression checklist. Verify the changed behavior and the important existing behaviors that depend on it. Include shared-component consumers, related workflows, responsive layouts, permissions, data compatibility, and integrations when they are in the impact scope.

Do not test only the new happy path. Check likely failure paths and neighboring behavior that could regress. Prioritize tests according to the assessed risk. If an affected area cannot be tested, record it as NOT VERIFIED and explain the remaining risk; do not treat a passing test in one area as proof that other dependants are safe.

## Task-level quality gates

For substantial multi-task work, use the approved task plan and the task ledger defined in `first-pass-quality-and-budget.md`.

Before a task starts, confirm its dependencies are COMPLETE. For each task, record its acceptance criteria, the check used for each criterion, the result (PASS, FAIL, or NOT VERIFIED), and evidence. A task is COMPLETE only when all mandatory task-specific checks pass. If a mandatory check fails or cannot be performed, mark the task BLOCKED or NEEDS INPUT; do not begin dependent tasks.

Run focused checks after each task. Include the relevant page, component, responsive layout, interaction, and regression checks for that task. A focused check is sufficient only for the behavior and risk it actually covers. Do not use a passing task check as proof that unrelated pages or workflows work.

After all task gates pass, run final cross-task integration and regression verification. Check that later work did not break earlier completed tasks, that shared components remain consistent, that responsive behavior works across relevant pages, and that complete user workflows succeed. Individual task passes do not replace this final integration gate.

Record correction rounds used for each task. The default correction limit is two targeted rounds per task. If required checks still fail, stop dependent work and report the blocker; never mark the task or overall project complete by exhausting the budget or relabeling a failure.

## Evidence labels and honesty

Use these labels consistently in audits, plans, and verification reports:

- **INFERRED FROM CODE (UNRENDERED):** a conclusion reconstructed from source files, configuration, content, or assets without observing the running interface. It can support AUDIT and PLAN, but it is not proof of actual rendering or behavior and never satisfies VERIFY.
- **RUNTIME CONFIRMED:** a behavior or visual result directly observed in the running product. Record the environment, device or viewport, method, and scenario so the observation can be understood and repeated.
- **NOT VERIFIED:** a check was not run, could not be run, lacks sufficient evidence, or remains uncertain. This includes unrendered visual results and untested runtime behavior. Do not replace this label with a guess or a confidence statement.

Keep source-inferred findings separate from runtime observations. A static check, source review, screenshot of a design file, mockup, or prototype does not prove an unobserved running workflow. Report PASS only for the exact check that was performed and passed; mark all other relevant checks NOT VERIFIED.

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


## Source-based visual reconstruction boundary

A screenshot is not required to understand an existing page. First inspect the available markup, CSS, JavaScript, assets, and relevant configuration, then produce a source-based Visual Structure Map. Use `code-to-visual-reconstruction.md` for whole-page reconstruction and `css-structural-visualization.md` for detailed CSS relationships; load both only when both scopes are needed.

**This source analysis is for AUDIT and PLAN only. It never satisfies VERIFY and must never be recorded as a verification PASS.** VERIFY requires separate checks of the running interface and relevant user workflows using available browser, runtime, device, or manual methods. A screenshot is optional, but actual behavior and rendering still need to be checked by an appropriate method. If a required check cannot be performed, mark it NOT VERIFIED. Record code-inferred and runtime-confirmed findings separately.
