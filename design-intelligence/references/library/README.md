# Local Design Reference Library

This folder is an optional template for a project-approved collection of design references. It is not a live database and does not fetch or synchronize sources automatically.

Keep entries concise. Store links, metadata, decisions, and small original notes rather than copying third-party websites, proprietary assets, or restricted component code.

## Suggested entry format

Create one Markdown file per source or pattern, or maintain a single project index if the collection is small.

```yaml
---
name: "Example source or pattern"
maintainer: "Organization or author"
url: "https://example.com/documentation"
product_or_component: "Component or system name"
version: "Exact version, release, or Unknown"
license: "Exact licence or Unknown"
date_checked: "YYYY-MM-DD"
platform: "Web / iOS / Android / Desktop / Cross-platform"
status: "reviewed"
---
```

Then record:

- **Useful for:** the task or pattern this reference supports.
- **Key notes:** a short summary written in your own words.
- **Project decision:** approved, rejected, adapted, or not yet reviewed.
- **Adaptation notes:** what must change to fit this product.
- **Evidence:** exact source section or link.
- **Limitations:** licence, accessibility, platform, version, or maintenance concerns.

## Entry status

Use one of these clear states:

- candidate — found, not yet reviewed.
- reviewed — source and licence checked; not automatically approved for implementation.
- approved — explicitly approved for the named project and scope.
- rejected — not suitable; record the reason briefly.
- stale — version or source needs another check.

Approval is project-specific. Do not carry an approval from one project into another.

## Maintenance

- Recheck live references before important decisions.
- Update the date and version only after checking the source.
- Keep a note of what changed and why.
- Do not silently overwrite an approved project decision.
- Do not save secrets, customer data, or private user information in this library.
- Follow the project's licence and attribution rules.

See [design-reference-intelligence.md](../design-reference-intelligence.md) for discovery, comparison, provenance, and licensing rules.
