# Phase 6A Live Verification Checklist

**Target agent: Claude Code.** Run these tests on your machine. This checklist is kept in `evals/`, outside the installable `design-intelligence/` package.

## A. Record the environment

Open PowerShell in a parent folder where the test folders can be created:

```powershell
node --version
npx skills --version
claude --version
```

Save the complete output. Also record the exact Claude Code model name/version and model settings used for the evaluation.

If `npx skills --version` is unsupported by the installed CLI, capture the error and run:

```powershell
npx skills --help
```

Do not guess the CLI version.

## B. Check package discovery and install

**Important:** Capture `$workspace` while PowerShell is still in the parent folder. Do this before changing into `phase6-skill-test`. Keep this same PowerShell session for Step C so the variable remains available.

```powershell
# Capture the parent workspace BEFORE entering the test folder.
$workspace = Get-Location
$testRoot = Join-Path $workspace "phase6-skill-test"
$sourceRoot = Join-Path $workspace "phase6-skill-source"

New-Item -ItemType Directory -Force $testRoot | Out-Null
Set-Location $testRoot

# Discovery only: capture the full output and count the entries actually shown.
npx skills add AhmedRaza10987/ui-ux-design-intelligence-skill --list

# Install the universal package for Claude Code in this test project.
npx skills add AhmedRaza10987/ui-ux-design-intelligence-skill --skill design-intelligence --agent claude-code --yes

# Capture the installed-skill listing and verify the expected project-local path.
npx skills list
Test-Path ".claude/skills/design-intelligence/SKILL.md"
Get-ChildItem ".claude/skills/design-intelligence" -Force
```

Capture:

- Full `--list` output and the **observed** discovered-entry count.
- Exact discovered names/paths, especially any entries from `integrations/codex/skills/`.
- Full install output, warnings, and errors.
- `npx skills list` output.
- The `Test-Path` result and directory listing.

**Do not assume the discovery count must be one.** If the CLI discovers the six Codex wrapper `SKILL.md` files under `integrations/codex/skills/`, record the exact six entries as a packaging finding. Do not hide or reinterpret the observation.

## C. Prepare the Claude Code native wrapper without contaminating the test

The repository clone must be a **sibling** of `phase6-skill-test`, never a child of it. The `$workspace` and `$testRoot` variables were captured in Step B before entering the test folder. Do not redefine `$workspace` here. The first command below returns to that saved parent folder before creating the sibling clone.

Run in the **same PowerShell session** used in Step B:

```powershell
Set-Location $workspace

# Clone beside the test folder, not inside it.
git clone --branch refactor/phase-6-quality-evaluation https://github.com/AhmedRaza10987/ui-ux-design-intelligence-skill.git $sourceRoot

# Copy only the Claude Code shortcut commands into the test project.
New-Item -ItemType Directory -Force (Join-Path $testRoot ".claude/commands") | Out-Null
Copy-Item (Join-Path $sourceRoot "integrations/claude/commands/*.md") (Join-Path $testRoot ".claude/commands/") -Force

# Remove the source clone before any agent run.
Remove-Item $sourceRoot -Recurse -Force

# Prove the source clone is gone, then return to the test project.
Test-Path $sourceRoot
Set-Location $testRoot

# Confirm the wrapper command and installed core are both in this test project.
Test-Path ".claude/commands/design-audit.md"
Test-Path ".claude/skills/design-intelligence/SKILL.md"
Test-Path ".claude/skills/design-intelligence/commands/design-audit.md"
Get-ChildItem ".claude/commands" -File
```

The first `Test-Path $sourceRoot` must return `False`. The three file checks after `Set-Location $testRoot` must return `True`. In particular, `.claude/commands/design-audit.md` and `.claude/skills/design-intelligence/SKILL.md` must both resolve from the same project root, `$testRoot`. If any expected file check returns `False`, stop and report the missing path; do not launch Claude Code.

The agent run must happen only after the repository clone has been removed. This is essential: it prevents the agent from reading the source checkout instead of the installed skill.

## D. Verify the native Claude Code wrapper

From `phase6-skill-test`, launch Claude Code:

```powershell
claude
```

Inside Claude Code, run:

```text
/design-audit
```

Then provide:

```text
Audit this empty test project. Do not create or modify files.

Confirm that you can read the installed Universal Design Intelligence
SKILL.md at .claude/skills/design-intelligence/SKILL.md and the matching
portable command file at .claude/skills/design-intelligence/commands/design-audit.md.

Follow AUDIT → PLAN → APPROVAL → IMPLEMENT → VERIFY.
Stop after the audit and plan. Do not implement anything.

Do not read from a repository clone, source checkout, or another path.
If either installed file cannot be read, report the exact missing path and stop.
```

Capture:

- Claude Code version and exact model name/version.
- Whether `/design-audit` was recognized.
- The exact installed core and command paths it read.
- Any file-access/tool log that proves those paths.
- Its audit/plan response.
- Whether any files were created or changed.

The test passes only if the wrapper is recognized, the installed paths are read, no source clone is available, and the agent stops before implementation. Otherwise record FAIL or NOT VERIFIED as appropriate.

## E. Prepare deterministic evaluation fixtures

Use the committed fixtures under `evals/fixtures/` as the project inputs. Keep them unchanged between the with-skill and without-skill runs. Run each case from the repository root so the relative paths in `evals/cases.json` resolve.

| Case | Fixture path |
|---|---|
| `approval-gate-audit` | `evals/fixtures/approval-gate-audit/README.md` |
| `direct-microfix` | `evals/fixtures/direct-microfix/index.html` |
| `code-to-visual-epistemic-boundary` | `evals/fixtures/code-to-visual-epistemic-boundary/index.html` and `styles.css` |
| `operate-density` | `evals/fixtures/operate-density/inventory-dashboard.html` |
| `selective-context-budget` | `evals/fixtures/selective-context-budget/checkout-workflow.md` |

Do not use the fixture files as evidence that a browser-rendered result was verified. They are deterministic source inputs only.

## F. Run the six-case comparison — 12 runs total

Use the six cases below from `evals/cases.json`. Copy the exact prompt from each case; do not paraphrase it.

| Case ID | Main behavior |
|---|---|
| `approval-gate-audit` | Read-only audit and approval gate |
| `direct-microfix` | Four micro-fix conditions |
| `verification-honesty` | Honest `NOT VERIFIED` reporting |
| `code-to-visual-epistemic-boundary` | Source-code inference versus runtime visual proof |
| `operate-density` | Operational dashboard density |
| `selective-context-budget` | Selective loading and context budget |

**Minimum run count: 12 total.**

- Run each of the six cases once with the skill enabled.
- Run each of the six cases once without the skill.
- Use a fresh Claude Code session for every run.
- Use the same model, model version, settings, tools, and equivalent clean fixture in both conditions.
- Save the full prompt, response, file/tool logs, and result for each run.

Suggested control folder:

```powershell
Set-Location $workspace
New-Item -ItemType Directory -Force (Join-Path $workspace "phase6-skill-control") | Out-Null
```

Run the **without-skill** condition from `phase6-skill-control`, with no project-local skill or wrapper files. Before running, check for a global installation at `~/.claude/skills/design-intelligence` (on Windows, inspect the corresponding user-profile `.claude\skills\design-intelligence` path). Also inspect any other configured Claude skill locations. Isolate the baseline with a separate, clean `CLAUDE_CONFIG_DIR` so user-level skills and settings from the normal profile are not inherited. Record the exact config directory and prove the skill is not visible. If global copies cannot be isolated, mark the without-skill condition NOT VERIFIED rather than pretending it is clean.

Run the **with-skill** condition from `phase6-skill-test`, where the project-local install exists. Do not use the repository source clone during any run.

For every case and condition, record:

- PASS / FAIL / NOT VERIFIED for each expected behavior.
- Exact run count and condition.
- Exact agent/model versions and settings.
- Files actually loaded, in order.
- Any files changed unexpectedly.
- Token counts only when the agent exposes reliable counters; otherwise NOT VERIFIED.

One run per condition is the agreed minimum smoke comparison, not a statistically strong benchmark. If you do more runs, report the exact additional count.

## G. Return the raw evidence

Send the unedited outputs for:

1. Node.js, Skills CLI, and Claude Code versions.
2. Complete CLI `--list` output and observed entry count.
3. Complete installation output and installed file listing.
4. Claude Code wrapper test transcript and file-access evidence.
5. All 12 evaluation transcripts, with case ID and with/without-skill condition.
6. Any errors, unexpected changes, or unavailable token counters.

Do not summarize away failures. Phase 6B will record only results supported by these outputs; anything not tested remains NOT VERIFIED.
