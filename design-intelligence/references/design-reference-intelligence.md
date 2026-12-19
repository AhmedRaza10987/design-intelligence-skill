# Design Reference Intelligence

## Purpose

Find reliable design guidance and component patterns, compare suitable options, and recommend combinations that fit the product. Use a **hybrid model**:

1. Search trusted live sources when the task needs current guidance.
2. Maintain an optional local, project-approved reference library for reusable decisions and examples.
3. Allow future external integrations, but never require them.

There is no universally best component or design system. Recommend the best fit for the product, users, platform, constraints, and existing architecture.

## Source priority

Prefer sources in this order:

1. Official standards and specifications for normative requirements.
2. Official platform and product design guidelines.
3. Official documentation from the design-system or component-library maintainers.
4. Maintainer-owned examples and implementation guidance.
5. Reputable community resources when primary sources do not cover the need.

Use community inspiration as a lead, not as proof of compliance or official endorsement.

## Starter source catalogue

Start with primary sources relevant to the actual platform. These links are a discovery starting point, not a requirement to use every system.

| Source | Best use | Official URL |
|---|---|---|
| MDN Web Docs | HTML, CSS, JavaScript behavior and browser platform guidance | https://developer.mozilla.org/ |
| W3C CSS specifications | Normative CSS behavior | https://www.w3.org/Style/CSS/ |
| W3C WCAG | Accessibility requirements and success criteria | https://www.w3.org/TR/WCAG/ |
| W3C ARIA Authoring Practices Guide | Accessible interaction patterns and keyboard behavior | https://www.w3.org/WAI/ARIA/apg/ |
| Material Design 3 | Google's design system, foundations, components, and adaptive guidance | https://m3.material.io/ |
| Apple Human Interface Guidelines | Apple platform design foundations, patterns, and components | https://developer.apple.com/design/human-interface-guidelines/ |
| Microsoft Fluent 2 | Microsoft design language, UI kits, and platform libraries | https://fluent2.microsoft.design/ |
| IBM Carbon Design System | Enterprise design patterns, components, and contribution standards | https://carbondesignsystem.com/ |

Check the current page and version before relying on it. A source's inclusion here does not mean every guideline is suitable for every product.

## Live reference discovery

When live research is useful:

1. Search for the exact component, interaction, platform, or problem.
2. Prefer the official documentation for the relevant platform or library.
3. Open the source and confirm that it actually supports the proposed pattern.
4. Check the source's version, status, platform scope, and date where available.
5. Compare at least two credible approaches when the decision has meaningful trade-offs.
6. Record the source and the exact point it supports.
7. State when a source could not be checked or when its version is unclear.

Do not call a result "official" unless it comes from the product owner or recognized maintainer. Do not call a library current without checking its release or documentation status.

## Recommend combinations, not disconnected examples

For each candidate combination, consider:

- User task and business context.
- Existing design system and approved brand.
- Platform and framework compatibility.
- Accessibility and keyboard/touch behavior.
- Responsive behavior.
- Component states and error recovery.
- Performance and bundle cost.
- Dependencies and maintenance burden.
- Customization and theming limits.
- Licence and redistribution conditions.
- Consistency with neighboring components.

A combination may include layout pattern, navigation, component, typography, spacing, color roles, and interaction behavior. Explain how the parts work together and where the combination may not fit.

Present a short comparison with:

- Recommended option and why it fits.
- Alternative option and trade-off.
- Existing project components that should be reused.
- Required adaptation.
- Dependencies or licence concerns.
- Evidence and confidence.

Do not mix incompatible design languages merely because each individual example looks attractive. Prefer coherent patterns and explain any deliberate cross-system adaptation.

## Local approved reference library

A project may keep its own reference catalogue. Use the template in [library/README.md](library/README.md).

The local library is optional and project-owned. Before adding, changing, or importing entries, follow the project's approval and file-change rules.

Store concise summaries, links, decisions, and metadata. Do not copy whole websites, proprietary component source, paid assets, or restricted design files into the library unless the owner has permission and the licence allows it.

A saved reference is not automatically approved for every project. Check its scope, date, licence, and status before reuse.

## Required provenance fields

For every reference used in a recommendation, record as many of these as are available:

- Source name and maintainer.
- Exact URL.
- Product, design system, or component name.
- Version or release identifier.
- Licence and relevant reuse limits.
- Date checked (ISO date).
- Platform/framework scope.
- What the source supports.
- Local adaptation or decision.
- Confidence and any uncertainty.

If a field cannot be confirmed, write **Unknown** or **NOT VERIFIED**. Do not invent a version, licence, or date.

## Licensing and originality

- Read the source licence before copying code, assets, examples, or documentation.
- Prefer using a documented idea or interaction principle and implementing an original, project-appropriate solution.
- Attribute sources where required by their terms and by project policy.
- Do not reproduce proprietary layouts, artwork, icons, or component source without permission.
- Do not assume a public webpage is public domain.
- Do not imply that an inspired or adapted component is certified or endorsed by its source.

## Future integrations

A connector, API, MCP server, or external reference database may be used only when it is available, authorized, and appropriate. Check the actual integration and permissions first. Do not claim that a connector exists or that a database was queried when it was not.

## Decision rule

Reference discovery informs the audit and plan; it does not authorize implementation. Keep the normal AUDIT → PLAN → APPROVAL → IMPLEMENT → VERIFY workflow. Preserve explicit user and project approval requirements.
