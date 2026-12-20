# Changelog

## Unreleased

## 0.2.0 — 2026-12-20

### Added
- **Phase 2 — Packaging separation:** moved agent-specific integrations and wrappers to repository-root `integrations/`, keeping `design-intelligence/` as the standalone universal skill package. Added package/license and wrapper-parity CI checks and updated integration guides.
- **Phase 3 — Core context optimization:** consolidated core routing, moved detailed evidence guidance into `references/verification.md`, and separated greenfield workflow, product design, implementation, and UX data-contract guidance into focused references.
- **Phase 4 — Reference optimization:** merged the former `workflow-efficiency.md` and `ux-principles.md` guidance into `references/workflow-and-ux-principles.md`, reduced duplicate audit/first-pass guidance, and added selective-loading evaluation and stale-reference checks.
- **Phase 5 — Documentation and templates:** clarified documentation ownership, added a reusable project-adapter starter template, and added an illustrative Operate-mode dashboard walkthrough under root `examples/`.
- **Phase 6 — Quality evaluation:** expanded evaluation coverage, added reproducible fixtures and live-verification instructions, and recorded evidence-backed skills CLI discovery and installation results in `evals/BENCHMARK.md`.

### Changed
- Kept platform-specific installation paths, manual setup, and native wrapper instructions in the relevant guides under `integrations/`; the root README retains one universal Quick Start command.
- Clarified that adapters can add stricter project rules but cannot silently weaken core approval protections or evidence honesty.
- Updated the universal skill metadata and body to version `0.2.0`.
- Documented the verified CLI packaging results separately from native wrapper execution and behavioral evaluation, which remain **NOT VERIFIED**.
- Kept the Snyk Med Risk assessment as an open pre-1.0 security-review item because the underlying finding has not been retrieved.

### Fixed
- Removed repeated `Added` headings from the historical changelog and grouped phase summaries under consistent sections.
- Removed duplicated or competing installation/update guidance across the root documentation and integration guides.

### Verification
- Automated repository CI checks validate package structure, frontmatter, links, metadata, and Markdown quality.
- Skills CLI discovery and installation were evidence-backed on 2026-12-20 with Node.js `v22.18.0` and skills CLI `1.5.18`; see `evals/BENCHMARK.md`.
- Claude Code native wrapper execution remains **NOT VERIFIED** because no authenticated Claude Code session was available.
- The 12-run behavioral evaluation remains **NOT VERIFIED** (0/12 runs completed); token/context-budget measurements also remain **NOT VERIFIED**.
- Snyk Med Risk remains an open pre-1.0 review item. No rating improvement or remediation is claimed.
- The root example is illustrative documentation, not a live benchmark or integration test. No benchmark numbers or measured performance improvements are claimed.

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
