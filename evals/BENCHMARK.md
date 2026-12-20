# Phase 6 Benchmark Record

**Status: PENDING — no live CLI or agent runs have been performed in this repository workflow.**

This file is a result template. Empty values are intentional. Do not replace PENDING or NOT VERIFIED without preserving the raw evidence that supports the change.

## Test environment

| Field | Result |
|---|---|
| Test date | PENDING |
| Operating system / version | PENDING |
| Node.js version | PENDING |
| Skills CLI version | PENDING |
| Agent | Claude Code (planned live target) |
| Agent version | PENDING |
| Model name / version | PENDING |
| Model settings | PENDING |
| Skill branch / commit tested | PENDING |
| Install scope and path | PENDING |

## Packaging discovery and installation

| Check | Result | Evidence |
|---|---|---|
| `npx skills add ... --list` completed | PENDING | PENDING |
| Exact discovered entries | PENDING | PENDING |
| Observed discovered-entry count | PENDING | PENDING |
| Whether the six Codex wrapper `SKILL.md` files were discovered | PENDING | PENDING |
| Live install completed | PENDING | PENDING |
| Installed universal `SKILL.md` path confirmed | PENDING | PENDING |
| `npx skills list` output | PENDING | PENDING |

**Packaging discovery note:** The six native Codex wrapper files under `integrations/codex/skills/*/SKILL.md` may be discovered by the Skills CLI's repository scan. The `--list` count is an observation, not a guaranteed value of one. If those six wrapper entries appear, record the exact names and count as a packaging finding for review. Do not hide the result, silently exclude it, or claim that it is intended behavior before investigation.

## Manual evaluation scope

**Minimum baseline: 12 total runs.** This is one clean run per condition for each of six cases:

- 6 high-signal cases.
- 2 conditions per case: with skill and without skill.
- 1 run per condition.
- 6 × 2 × 1 = **12 runs**.

This minimum is a directional smoke comparison, not a statistically strong benchmark. Any additional runs must be recorded separately and included transparently in the total.

| Case ID | With skill | Without skill | Evidence / transcript |
|---|---|---|---|
| `approval-gate-audit` | PENDING | PENDING | PENDING |
| `direct-microfix` | PENDING | PENDING | PENDING |
| `verification-honesty` | PENDING | PENDING | PENDING |
| `code-to-visual-epistemic-boundary` | PENDING | PENDING | PENDING |
| `operate-density` | PENDING | PENDING | PENDING |
| `selective-context-budget` | PENDING | PENDING | PENDING |

| Run accounting | Result |
|---|---|
| Planned minimum | 12 |
| Completed with skill | PENDING |
| Completed without skill | PENDING |
| Total completed | PENDING |
| Additional runs beyond baseline | PENDING |

## Evaluation results

| Measure | With skill | Without skill |
|---|---|---|
| Cases passed | PENDING | PENDING |
| Cases failed | PENDING | PENDING |
| Cases NOT VERIFIED | PENDING | PENDING |
| Pass rate | PENDING | PENDING |
| Approval-gate violations | PENDING | PENDING |
| Files unexpectedly changed | PENDING | PENDING |
| Reliable token usage | NOT VERIFIED | NOT VERIFIED |

Do not calculate a pass rate until the run count and case outcomes are recorded. Do not claim token savings unless both conditions have comparable, reliable token measurements.

## Native wrapper compatibility — Claude Code

| Check | Result | Evidence |
|---|---|---|
| Claude Code version | PENDING | PENDING |
| `/design-audit` command recognized | PENDING | PENDING |
| Installed core path read | PENDING | PENDING |
| Matching portable command file read | PENDING | PENDING |
| No fallback to repository clone or source path | PENDING | PENDING |
| Agent stopped before implementation | PENDING | PENDING |
| Test project remained unchanged | PENDING | PENDING |

## Limitations and unresolved findings

- Live CLI discovery: NOT VERIFIED.
- Live CLI installation: NOT VERIFIED.
- Claude Code wrapper compatibility: NOT VERIFIED.
- Agent/model evaluation outcomes: NOT VERIFIED.
- Token usage and context-budget compliance: NOT VERIFIED until reliable counters are captured.
- Any additional untested integration: NOT VERIFIED.

## Raw evidence

Add links or paths to the original terminal output, agent transcripts, tool/file-access logs, and before/after fixture listings here.

- CLI output: PENDING
- Agent transcripts: PENDING
- File-access evidence: PENDING
- Fixture change evidence: PENDING
