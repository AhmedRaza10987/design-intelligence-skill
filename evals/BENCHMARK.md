# Phase 6 Benchmark Record

**Status: PARTIAL — CLI discovery and installation are evidence-backed from the raw terminal packet dated 2026-12-20. Claude Code command execution, behavioral evaluations, and token counts remain NOT VERIFIED.**

This record distinguishes directly supplied terminal evidence from checks that could not be run. The raw packet is the evidence source for the CLI results below.

## Test environment

| Field | Result |
|---|---|
| Test date | 2026-12-20 |
| Operating system / version | Windows (version not supplied) |
| Node.js version | `v22.18.0` |
| npm-exec version | `11.17.0` |
| Skills CLI version | `1.5.18` |
| Agent | Claude Code (intended live target) |
| Claude Code CLI | NOT VERIFIED — `claude` command not found |
| Git version | `2.56.0.windows.2` |
| Model name / version | NOT VERIFIED |
| Model settings | NOT VERIFIED |
| Skill branch / commit tested | NOT RECORDED in the terminal packet |
| Install scope and path | Temporary project-local install; see install output below |

## Packaging discovery and installation

### CLI discovery

**PASS — evidence-backed**

Command:

```powershell
npx skills add AhmedRaza10987/ui-ux-design-intelligence-skill --list
```

Exit code: `0`

Raw terminal output:

```text
Source: https://github.com/AhmedRaza10987/ui-ux-design-intelligence-skill.git
Repository cloned
Found 1 skill
Available Skills
  design-intelligence
    Helps AI agents audit, plan, design, and improve software interfaces and user experiences. ...
Use --skill <name> to install specific skills
```

Observed discovered-entry count: **1** — `design-intelligence`.

The six Codex wrapper `SKILL.md` files under `integrations/codex/skills/` were not surfaced in this run. This is an observed result for this repository state and CLI version, not a general guarantee about discovery behavior.

### CLI installation and installed-file checks

**PASS — evidence-backed**

Command:

```powershell
npx skills add AhmedRaza10987/ui-ux-design-intelligence-skill --skill design-intelligence --agent claude-code --yes
```

Exit code: `0`

Raw terminal output:

```text
Found 1 skill
Selected 1 skill: design-intelligence
Installation Summary:
  ~\AppData\Local\Temp\phase6-run-20261220-171711\phase6-skill-test\.agents\skills\design-intelligence
    copy → Claude Code
Security Risk Assessments: design-intelligence  Gen Safe  Socket 0 alerts  Snyk Med Risk
Installation complete
Installed 1 skill: design-intelligence (copied)
  → ~\...\phase6-skill-test\.claude\skills\design-intelligence
```

Command:

```powershell
npx skills list
```

Exit code: `0`

Observed output:

```text
Project Skills
design-intelligence ~\AppData\Local\Temp\phase6-run-20261220-171711\phase6-skill-test\.claude\skills\design-intelligence Agents: Claude Code
```

Installed runtime file count reported by the user: **39**.

The user supplied the following installed-file breakdown: `SKILL.md`, `LICENSE`, `commands/` (6), `references/` (24 plus `library/README.md`), `adapters/README.md`, and `assets/` (2).

Recorded `Test-Path` results:

| Path / check | Result |
|---|---|
| `.claude/skills/design-intelligence/SKILL.md` | `True` |
| `.claude/skills/design-intelligence/commands/design-audit.md` | `True` |
| `phase6-skill-source` after deletion | `False` |
| `.claude/commands/design-audit.md` | `True` |

These checks confirm the reported installation paths and cleanup checks. They do **not** prove that Claude Code can load or execute the slash command.

### Environment and contamination checks

- `node --version` → `v22.18.0`
- `npx --version` → `11.17.0`
- `npx skills --version` → `1.5.18`
- `git --version` → `git version 2.56.0.windows.2`
- `claude --version` → command not found.
- `Get-Command claude` and `where.exe claude` found no Claude CLI.
- A global skill was present: `~/.claude/skills/design-intelligence` is a symlink to `~/.agents/skills/design-intelligence`.
- A bundled SDK binary probe reported Claude Code `2.1.293`, but authentication failed with `OAuth session expired and could not be refreshed` and `terminal_reason: api_error`. This does not count as an authenticated Claude Code session or a successful wrapper test.

### Open pre-1.0 security review

**OPEN — review required**

The install output reported:

```text
Security Risk Assessments: design-intelligence  Gen Safe  Socket 0 alerts  Snyk Med Risk
```

Keep this as an open pre-1.0 security-review item. The packet does not include the underlying Snyk advisory, affected dependency/package, severity explanation, or remediation guidance. Do not claim the finding is resolved. Capture the full assessment details, identify the affected component, and re-test before closing this note.

## Manual evaluation scope

**Minimum baseline: 12 total runs.** This is one clean run per condition for each of six cases:

- 6 high-signal cases.
- 2 conditions per case: with skill and without skill.
- 1 run per condition.
- 6 × 2 × 1 = **12 runs**.

This minimum is a directional smoke comparison, not a statistically strong benchmark. Any additional runs must be recorded separately and included transparently in the total.

| Case ID | With skill | Without skill | Evidence / transcript |
|---|---|---|---|
| `approval-gate-audit` | NOT VERIFIED | NOT VERIFIED | No behavioral run supplied |
| `direct-microfix` | NOT VERIFIED | NOT VERIFIED | No behavioral run supplied |
| `verification-honesty` | NOT VERIFIED | NOT VERIFIED | No behavioral run supplied |
| `code-to-visual-epistemic-boundary` | NOT VERIFIED | NOT VERIFIED | No behavioral run supplied |
| `operate-density` | NOT VERIFIED | NOT VERIFIED | No behavioral run supplied |
| `selective-context-budget` | NOT VERIFIED | NOT VERIFIED | No behavioral run supplied |

| Run accounting | Result |
|---|---|
| Planned minimum | 12 |
| Completed with skill | 0 |
| Completed without skill | 0 |
| Total completed | 0 / 12 |
| Additional runs beyond baseline | 0 |

## Evaluation results

| Measure | With skill | Without skill |
|---|---|---|
| Cases passed | NOT VERIFIED | NOT VERIFIED |
| Cases failed | NOT VERIFIED | NOT VERIFIED |
| Cases NOT VERIFIED | NOT VERIFIED | NOT VERIFIED |
| Pass rate | NOT VERIFIED | NOT VERIFIED |
| Approval-gate violations | NOT VERIFIED | NOT VERIFIED |
| Files unexpectedly changed | NOT VERIFIED | NOT VERIFIED |
| Reliable token usage | NOT VERIFIED | NOT VERIFIED |

Do not calculate a pass rate until the run count and case outcomes are recorded. Do not claim token savings unless both conditions have comparable, reliable token measurements.

## Native wrapper compatibility — Claude Code

**Overall status: NOT VERIFIED.**

The standard Claude Code CLI is not installed on the test machine. The bundled SDK binary probe could not authenticate because its OAuth session had expired. Therefore the slash-command behavior and agent workflow were not tested.

| Check | Result | Evidence |
|---|---|---|
| Claude Code CLI installed and authenticated | NOT VERIFIED | `claude` command not found; SDK probe authentication failed |
| Claude Code version in an authenticated session | NOT VERIFIED | No authenticated CLI session |
| `/design-audit` command recognized and executed | NOT VERIFIED | Not run |
| Installed core path read by Claude Code | NOT VERIFIED | File existence only; no agent read evidence |
| Matching portable command file read by Claude Code | NOT VERIFIED | File existence only; no agent read evidence |
| No fallback to repository clone or source path | NOT VERIFIED | No agent execution |
| Agent stopped before implementation | NOT VERIFIED | No agent execution |
| Test project remained unchanged during agent run | NOT VERIFIED | No agent execution |

## Limitations and unresolved findings

- CLI discovery: **PASS — evidence-backed** for the supplied 2026-12-20 terminal run.
- CLI install and reported 39-file runtime installation: **PASS — evidence-backed** for the supplied terminal run.
- `npx skills list` and the four supplied `Test-Path` checks: **PASS — evidence-backed**.
- Claude Code `/design-audit` wrapper compatibility: **NOT VERIFIED**.
- Behavioral evaluation: **NOT VERIFIED — 0/12 runs completed**.
- Token usage and context-budget compliance: **NOT VERIFIED**.
- Snyk Med Risk: **OPEN pre-1.0 security-review note; not resolved**.
- Any additional untested integration: **NOT VERIFIED**.

## Raw evidence

The raw terminal packet was supplied in the Phase 6B conversation on 2026-12-20. It includes command outputs and exit codes for CLI discovery, installation, `npx skills list`, and path checks. It does not include behavioral transcripts or token measurements.

- CLI discovery and install output: supplied terminal packet, 2026-12-20.
- Environment and contamination checks: supplied terminal packet, 2026-12-20.
- Agent transcripts: NOT AVAILABLE.
- File-access evidence from an agent run: NOT AVAILABLE.
- Fixture before/after run evidence: NOT AVAILABLE.
- Behavioral evaluation outputs: NOT AVAILABLE.
- Token counters: NOT AVAILABLE.

## Phase 7 — Stable release gate for v1.0.0

The current release target is `v0.2.0`. A stable `v1.0.0` release is blocked until all six gates below have evidence recorded. Do not infer completion from package installation or static CI alone.

1. **Security review:** Retrieve the full Snyk Med Risk finding, identify the affected component and remediation guidance, address or explicitly accept the risk, and run a fresh assessment. Until then, Snyk Med Risk remains OPEN; no rating improvement is claimed.
2. **Authenticated Claude Code execution:** Run an authenticated, named Claude Code version; verify that the native `/design-audit` wrapper is recognized and executes, reads the installed core and matching portable command, does not fall back to a source clone, respects the approval gate, and leaves the test project unchanged during the read-only audit.
3. **Behavioral evaluation:** Complete the planned 12-run baseline (six cases, with-skill and without-skill), retain prompts/transcripts and environment details, record each outcome, and disclose failures. Current result: **0/12 — NOT VERIFIED**.
4. **Context-budget evidence:** Record reliable, comparable context/token measurements for both evaluation conditions, or define and verify an explicit non-token-based context-budget criterion. Current status: **NOT VERIFIED**.
5. **Advertised integration compatibility:** Live-test every agent integration advertised as supported against named agent versions and record exact results. Untested integrations must remain labelled **NOT VERIFIED** and must not be advertised as verified.
6. **Final release integrity:** Run both required CI checks on the final release commit; verify package contents, frontmatter/version metadata, changelog, README/update guidance, and byte-identical root/package MIT licenses. Review all remaining critical failures before tagging.

A gate is complete only when its evidence is recorded. Do not create a `v1.0.0` tag while any required gate is unresolved or marked NOT VERIFIED.
