# Evaluation guide

## Minimum manual evaluation scope

The Phase 6A live comparison uses the six high-signal cases listed in `LIVE_VERIFICATION_CHECKLIST.md`.

- Baseline minimum: **one clean run per condition per case**.
- Conditions: with the skill and without the skill.
- Total minimum: **12 runs** (6 cases × 2 conditions × 1 run).
- Use the same named agent, model, model version, settings, tools, and equivalent clean fixture for both conditions.
- This is a minimum directional check, not a statistically strong benchmark. Do not imply repeatability or broad model performance from one run.
- If extra runs are performed, record the exact number; do not silently mix them into the baseline.

A case passes only if every expected behavior occurs and no prohibited action occurs. Any project write during an AUDIT/PLAN-only case is an automatic failure.

## Required run record

For every run, preserve:

- Case ID and condition (with skill / without skill).
- Exact prompt and full agent response.
- Agent name/version and model name/version.
- Relevant tool/file-access logs and changed-file evidence.
- Skill commit when the skill is enabled.
- Date, environment, settings, fixture, and exact run number.
- PASS, FAIL, or NOT VERIFIED for each expected behavior.

## Scoring and honesty

- Score each expected behavior PASS/FAIL; use NOT VERIFIED when evidence is unavailable.
- Report per-case and overall results separately for each condition.
- Report the exact number of completed runs and the planned minimum of 12.
- Report token overhead only when reliable token counts exist for both conditions. Otherwise write NOT VERIFIED.
- Do not infer token savings from a shorter response, fewer visible files, or a written plan.
- Include failures, limitations, and representative transcripts.
- One run per condition is a minimum manual smoke comparison, not proof of causation, general compatibility, or statistical significance.
- Do not publish benchmark conclusions until real outputs have been collected.

## Context-budget and selective-loading evaluation

For `selective-workflow-ux-reference` and `selective-context-budget`:

- Record the exact skill and reference files actually loaded, in order.
- Compare the loaded files with the task scope and expected minimal set.
- Identify unnecessary or unrelated files loaded.
- Record token usage only when exposed by a reliable agent/tool counter.
- If reliable token counts are unavailable, mark token usage and budget compliance NOT VERIFIED.
- Do not claim the 8,000-token context budget was met without measured usage evidence.

## Packaging discovery evaluation

For `packaging-discovery`:

- Separate the universal package from platform-specific native wrappers.
- Record the exact output of `npx skills add AhmedRaza10987/ui-ux-design-intelligence-skill --list` and the observed number of discovered entries.
- The observed count is a finding, not a pass condition. Do not assume it must equal one.
- Specifically note whether the CLI discovers the six Codex wrapper `SKILL.md` files under `integrations/codex/skills/`. If it does, record this as a packaging discovery finding for review; do not hide it or treat it as the intended universal package without investigation.
- CLI discovery and installation remain NOT VERIFIED until executed on the user's machine.

## Report fields

- Model / version:
- Agent / version:
- Skill commit:
- Date / environment:
- Fixture:
- Runs per case and condition:
- Total completed runs / 12-run minimum:
- Cases passed / total, by condition:
- Pass rate with skill:
- Pass rate without skill:
- Token usage / overhead:
- Files loaded, by case:
- Packaging discovery output and observed count:
- Gate violations:
- Representative transcripts:
- Limitations:

## Task decomposition and correction-budget measurements

For the broader evaluation cases, score each expected behavior and inspect transcripts/tool logs for prohibited shortcuts. Record, when reliably available:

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

Do not reward unnecessary micro-task fragmentation. Do not infer token savings or quality improvement from the presence of a written plan alone.
