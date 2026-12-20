# Changelog

## Unreleased

### Added
- **Phase 2 — Packaging separation:** moved agent-specific integrations and wrappers to repository-root `integrations/`, keeping `design-intelligence/` as the standalone universal skill package. Added package/license and wrapper-parity CI checks and updated integration guides.
- **Phase 3 — Core context optimization:** consolidated core routing, moved detailed evidence guidance into `references/verification.md`, and separated greenfield workflow, product design, implementation, and UX data-contract guidance into focused references.
- **Phase 4 — Reference optimization:** merged the former `workflow-efficiency.md` and `ux-principles.md` guidance into `references/workflow-and-ux-principles.md`, reduced duplicate audit/first-pass guidance, and added selective-loading evaluation and stale-reference checks.
- **Phase 5 — Documentation and templates:** clarified documentation ownership, added a reusable project-adapter starter template, and added an illustrative Operate-mode dashboard walkthrough under root `examples/`.

### Changed
- Kept platform-specific installation paths, manual setup, and native wrapper instructions in the relevant guides under `integrations/`; the root README retains one universal Quick Start command.
- Clarified that adapters can add stricter project rules but cannot silently weaken core approval protections or evidence honesty.
- Preserved the draft version state; no `1.0.0` release or version bump is included in this work.

### Fixed
- Removed repeated `Added` headings from the Unreleased history and grouped the phase summaries under one consistent set of changelog sections.
- Removed duplicated or competing installation/update guidance across the root documentation and integration guides.

### Verification
- Automated repository CI checks are the source of truth for this pull request and must pass before review.
- The root example is illustrative documentation, not a live benchmark or integration test.
- Live skills CLI installation and Claude Code, Gemini CLI, and Codex compatibility remain **NOT VERIFIED** pending Phase 6.
- No benchmark numbers or measured performance improvements are claimed.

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

### Fixed
- Removed conflicting approval wording that limited the approval requirement to external projects.
- Removed the instruction to load every project adapter document together.

### Removed
- Removed the Entire-specific adapter from this universal public package. Project-specific rules should be maintained separately and included only in an authorized project adapter.

### Verification
- Agent integrations remain NOT VERIFIED; no live compatibility tests were performed.
- Automated Markdown, link, and cross-reference checks had not yet been run at the time of this draft.
