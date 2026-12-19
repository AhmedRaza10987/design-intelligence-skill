# Changelog

## Unreleased

### Fixed
- Added the required Agent Skills YAML frontmatter (`name` and `description`) to `SKILL.md`.
- Corrected the core skill's license statement to match the MIT license.

### Changed
- Added direct `npx skills add` installation instructions to the root and package READMEs.

### Added
- Added a repository-root README as the public landing page.
- Expanded package documentation with a clearer feature overview, installation steps, examples, package structure, limitations, and release checks.

### Changed
- Added the MIT license with the confirmed copyright notice: `Copyright (c) 2026 BigSky`.
- Improved repository navigation between the root README and the skill package documentation.

### Verification
- Documentation updates committed to the default branch.
- Full Markdown lint, repository-wide link checks, and live agent compatibility tests remain NOT VERIFIED.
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
