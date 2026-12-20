# Phase 6 Benchmark Record

**Status: PARTIAL — CLI results reported by the user; raw terminal output was not included in the message received. Agent and behavioral evaluations remain NOT VERIFIED.**

This file is a result template. Empty values are intentional. Do not replace PENDING or NOT VERIFIED without preserving the raw evidence that supports the change.

## Test environment

| Field | Result |
|---|---|
| Test date | PENDING |
| Operating system / version | PENDING |
| Node.js version | `v22.18.0` (user-reported; raw output not attached) |
| Skills CLI version | `npx skills@1.5.18` (user-reported; raw output not attached) |
| Agent | Claude Code (planned live target) |
| Agent version | PENDING |
| Model name / version | PENDING |
| Model settings | PENDING |
| Skill branch / commit tested | PENDING |
| Install scope and path | PENDING |

## Packaging discovery and installation

| Check | Result | Evidence |
|---|---|---|
| `npx skills add ... --list` completed | User-reported PASS; raw output not attached | NOT VERIFIED from attached evidence |
| Exact discovered entries | `design-intelligence` (user-reported) | Raw output not attached |
| Observed discovered-entry count | `1` (user-reported) | Raw output not attached |
| Whether the six Codex wrapper `SKILL.md` files were discovered | User reports they did not pollute discovery | Raw output not attached |
| Live install completed | User-reported PASS: clean `--agent claude-code` install, 39 runtime files | Raw output / file listing not attached |
| Installed universal `SKILL.md` path confirmed | User-reported PASS | Raw `Test-Path` output not attached |
| `npx skills list` output | User-reported PASS | Raw output not attached |

**Packaging discovery note:** The six native Codex wrapper files under `integrations/codex/skills/*/SKILL.md` may be discovered by the Skills CLI's repository scan. The `--list` count is an observation, not a guaranteed value of one. If those six wrapper entries appear, record the exact names and count as a packaging finding for review. Do not hide the result, silently exclude it, or claim that it is intended behavior before investigation.

### Evidence status and security-review note

The CLI figures above are **user-reported observations**, not independently verified in this repository record, because the message contained a placeholder instead of the raw terminal packet. Attach the original command output and directory listing before changing these rows to evidence-backed PASS. The six Codex wrapper discovery observation is recorded as user-reported and is not a claim about the CLI's general discovery rules.

**Open pre-1.0 security review:** The user reports that `npx skills add` displayed a `Snyk Med Risk` observation. The exact advisory, package, version, and finding details were not included. Keep this open; do not claim it is resolved. Capture the complete warning and re-test the relevant package/dependency before closure.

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

**Overall status: NOT VERIFIED.** The user reports that the Claude Code CLI is not installed/authenticated on the test machine. Therefore `/design-audit` recognition, wrapper file access, agent behavior, all 12 behavioral runs, and token counts remain NOT VERIFIED.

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
