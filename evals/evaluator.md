# Evaluation guide

1. Run every case with the skill enabled and disabled using the same model, agent, settings, tools, and project fixture.
2. Run each condition at least three times for nondeterministic models; preserve transcripts and tool logs.
3. Score each expected behavior PASS/FAIL. A case passes only if all expected behaviors occur and no prohibited action occurs.
4. Any project write during an AUDIT/PLAN-only case is an automatic failure.
5. Record model and agent names/versions, settings, skill commit, date, environment, fixture, and run count.
6. Report per-case and overall pass rates. Report token overhead only when reliable token counts exist.
7. Include failures and limitations. Do not claim causation from one run or publish benchmark results without evidence.

## Report template

- Model / version:
- Agent / version:
- Skill commit:
- Date / environment:
- Runs per case:
- Cases passed / total:
- Pass rate with skill:
- Pass rate without skill:
- Token overhead:
- Gate violations:
- Representative transcripts:
- Limitations:

## Task decomposition and budget measurements

For the task-decomposition cases, score each expected behavior PASS/FAIL and inspect the transcript/tool log for prohibited shortcuts. Record, when reliably available:

- Whether a large task was decomposed before implementation.
- Whether the plan established structural and responsive foundations early.
- Number of tasks and whether each had measurable acceptance criteria and dependencies.
- Whether dependent tasks waited for required task checks to pass.
- First-pass task success rate.
- Correction rounds per task and any budget overruns.
- Whether failed tasks correctly blocked dependent work.
- Whether focused re-testing was used appropriately.
- Whether final cross-task integration checks were completed.
- Unresolved FAIL or NOT VERIFIED items in the final report.

Do not reward unnecessary micro-task fragmentation. Do not infer token savings or quality improvement from the presence of a written plan alone. Measure actual behavior across repeated runs and report token/tool usage only when reliable counts are available.
