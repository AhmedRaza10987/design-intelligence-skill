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
