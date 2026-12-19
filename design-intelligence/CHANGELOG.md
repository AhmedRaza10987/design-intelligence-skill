# Changelog

## Unreleased

### Added
- Added Surface Modes: Operate, Transact, Persuade, and Read.
- Added a read-only tool boundary for AUDIT and PLAN, with an explicit note that instructions are not a technical sandbox.
- Tightened micro-fix eligibility into four objective conditions.
- Added persistent project design-state guidance with approval and provenance safeguards.
- Standardized static-versus-runtime evidence labels.
- Added adversarial evaluation cases and a repeatable evaluation method.
- Added initial CI checks for Markdown, JSON, TOML, and internal links.

### Fixed
- Removed duplicate plan and rollback entries in audit-and-reporting.md.

### Added
- Added mandatory change-impact and risk assessment to relevant audits: map affected areas and dependencies, identify possible breakages, rate risk, and specify safeguards and regression checks.
- Added a think-before-building rule: challenge the first idea, reuse existing capabilities, and choose the simplest effective solution without sacrificing quality or safety.
- Added explicit rules against guessing or filling missing user/business information, plus a short understanding-and-recommendation practice across core workflows and shortcuts.
- Added code-to-visual reconstruction so agents can understand likely page appearance from HTML, CSS, JavaScript, and assets without requiring screenshots.
- Added CSS structural visualization guidance for page hierarchy, layout relationships, responsive rules, and dynamic states.
- Added hybrid design-reference discovery with trusted live sources, an optional local library template, provenance metadata, and licence safeguards.
- Added optional guidance for browser automation, accessibility checks, performance audits, and manual verification when tools are available.
- Added a risk-based micro-fix path while preserving explicit approval requirements and the full workflow for higher-risk changes.
- Added a root-level MIT license file so GitHub can detect the repository license.

### Changed
- Connected source-based visual reconstruction and design-reference discovery to the core skill, page/layout guidance, component guidance, audit shortcuts, and verification guidance.
- Marked Claude Code, Gemini CLI, and Codex native shortcut wrappers as EXPERIMENTAL and NOT VERIFIED until tested with named agent versions.
- Clarified the direct skill-folder install URL's status and added troubleshooting guidance for CLI and Node.js compatibility.
- Clarified that separately copied shortcut wrappers must be recopied when updating the package.

### Verification
- Repository file contents and links updated on the feature branch.
- Live installation, Claude Code, Gemini CLI, and Codex execution remain NOT VERIFIED.
- Automated Markdown lint, full link checking, YAML/TOML parsing, and browser verification remain NOT VERIFIED.
- No release tag has been created.

## 0.1.0 — draft

### Added
- Initial universal core and focused reference documents.
- Agent integration guides (compatibility not yet verified).
- Generic project adapter guidance and template.

### Changed
- Clarified that explicit owner approval is required before every implementation or project-file change, including local work.
- Made universal core guidance technology-neutral and clarified that web-specific techniques are examples where applicable.
- Expanded accessibility guidance with WCAG 2.2 AA contrast references and a clear distinction between minimum target-size criteria and the recommended 44 × 44 CSS pixel touch target.
- Added practical image, caching, lazy-loading, request-reduction, and network-throttling guidance.
- Expanded verification to cover complete user workflows as well as individual pages.
- Improved agent integration setup, file-loading, and verification instructions.
- Clarified that adapters are loaded selectively and cannot override core rules.

### Fixed
- Removed conflicting approval wording that limited the approval requirement to external projects.
- Removed the instruction to load every project adapter document together.

### Removed
- Removed the Entire-specific adapter from this universal public package. Project-specific rules should be maintained separately and included only in an authorized project adapter.

### Verification
- Agent integrations remain NOT VERIFIED; no live compatibility tests were performed.
- Automated Markdown, link, and cross-reference checks have not yet been run.
