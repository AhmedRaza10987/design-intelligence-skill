# Code-to-Visual Reconstruction

## Purpose

Understand how an interface is likely structured and presented by reading its source code. A screenshot is **not required** to begin or complete a source-based understanding.

This is a reasoned reconstruction from HTML, CSS, JavaScript, templates, configuration, content, and assets. It is not a pixel-perfect browser render. Keep those two claims separate.

**Workflow boundary: this document supports AUDIT and PLAN only. A source-based reconstruction, Visual Structure Map, confidence rating, or code review is never visual proof and never satisfies the VERIFY gate. VERIFY requires separate checks of the running interface and relevant workflows. If runtime/browser/device checks are unavailable, report them as NOT VERIFIED; do not convert source-based confidence into a verification PASS.**

## Inspect the complete evidence

Inspect what is available before describing the page:

1. **Structure:** HTML, server templates, component markup, routes, and reusable layout partials.
2. **Styles:** linked and imported stylesheets, CSS modules, Sass/Less sources, utility classes, design tokens, framework configuration, and relevant inline styles.
3. **Behavior:** JavaScript/TypeScript, event handlers, component state, route changes, conditional rendering, DOM updates, and data-loading logic.
4. **Content and data:** representative records, API response shapes, localization, user roles, and empty or populated conditions where available.
5. **Assets:** image files, SVGs, icons, fonts, logos, and their dimensions or metadata.
6. **Runtime configuration:** build configuration, theme providers, CSS-in-JS configuration, feature flags, and environment-specific styling when available.

Follow imports and references far enough to understand the page. Do not assume that one HTML file or one stylesheet contains the whole interface.

## Reconstruct the visual model

Build an internal model in this order:

1. **Page frame:** viewport assumptions, page background, application shell, header, navigation, sidebar, footer, and overlays.
2. **Content hierarchy:** major regions, section order, headings, primary information, secondary information, and actions.
3. **Layout relationships:** parent-child structure, nesting, flex/grid relationships, columns, alignment, gaps, width constraints, and overflow.
4. **Positioning and layers:** normal flow, fixed or sticky elements, stacking contexts, overlays, dialogs, dropdowns, and z-index relationships.
5. **Visual language:** colors, typography, font weights, line heights, spacing, borders, radii, shadows, icons, and image treatment.
6. **Responsive rules:** media/container queries, breakpoint changes, hidden or reordered regions, mobile navigation, wrapping, and overflow behavior.
7. **Dynamic states:** JavaScript-controlled visibility, selected/active states, validation, loading, errors, expanded sections, and interaction-driven layout changes.

Explain the result as a readable **Visual Structure Map**. A nested outline is enough; use a Mermaid diagram or another text diagram only when it makes relationships clearer.

Example format:

```text
Application Shell
├── Top Bar
│   ├── Brand
│   ├── Global Search
│   └── Account Actions
├── Side Navigation
└── Main Content
    ├── Page Heading + Primary Action
    ├── Summary Cards
    └── Results Table
        ├── Filters
        ├── Table Header
        └── Data Rows
```

This example is only a format illustration. Never assume a project has these regions.

## Read CSS as a connected system

Do not read CSS as isolated declarations. Trace how rules combine and affect the same elements.

Check:

- Selector matches and DOM relationships.
- Cascade origin, importance, cascade layers, specificity, scoping proximity, and source order.
- Inherited properties, custom properties, and token references.
- Media queries, container queries, feature queries, and print rules.
- Pseudo-elements and pseudo-classes that add content or change appearance.
- CSS variables and theme changes.
- Framework utilities, generated classes, and component-scoped styles.
- Font loading, fallback fonts, image sizing, and intrinsic dimensions.
- Transitions and animations that affect visible states.

When source rules conflict, explain which rule is likely to win and why. Do not guess based on selector specificity alone; the cascade has earlier precedence steps.

## Read JavaScript as part of the visual system

JavaScript can change what a user sees. Trace only the behavior relevant to the requested page:

- Initial state and default values.
- Conditions that show, hide, add, or remove elements.
- Event handlers and the visible result of each interaction.
- Route or tab changes.
- Data loading and the difference between loading, empty, populated, and failed states.
- Role, permission, or feature-flag conditions.
- Runtime class/style changes and dynamically inserted content.

If a behavior depends on an API response, account, permission, or runtime value that is unavailable, describe the possible states and mark the exact appearance as unknown.

## Confidence and evidence

Label important conclusions:

- **High confidence:** directly supported by complete relevant source, such as explicit markup, styles, assets, and state logic.
- **Medium confidence:** supported by source, but a dependency, runtime value, font, browser default, or build transformation is not fully available.
- **Low confidence:** based on incomplete source or an assumption that could materially change the result.

For each important conclusion, name the supporting files, selectors, components, or logic. Separate:

- **Code-inferred:** reconstructed from source.
- **Runtime-confirmed:** observed in a running application or through available runtime inspection.
- **Unknown / NOT VERIFIED:** missing or conflicting evidence.

Do not label a source-inferred result as browser-confirmed.

## Limits

Source code alone may not reveal the exact final pixels. Rendering can depend on browser engine, viewport, device pixel ratio, user settings, fonts, remote data, feature flags, build-time transforms, browser defaults, extensions, and runtime environment.

If a required source file, stylesheet, asset, font, data shape, or runtime condition is missing, say so. Do not silently invent it.

## Screenshots and browser checks

- Do not require a screenshot before understanding or auditing source code.
- Do not stop source analysis merely because a browser is unavailable.
- Use a screenshot or browser inspection only when it adds value, such as checking exact spacing, clipping, rendering differences, or a disputed visual detail.
- A screenshot is optional evidence for visual confirmation, not a prerequisite for source-based reconstruction.
- If no browser or screenshot is available, deliver the Visual Structure Map and mark pixel-level appearance as NOT VERIFIED.

## Tooling

Use existing parsers, IDE features, language servers, browser tools, and project commands when available. Inspect what is already installed first. Do not add a package, dependency, build step, or project configuration only to produce a visual map unless the owner approves it.

## Output

A useful reconstruction report contains:

1. Page purpose and viewport assumptions.
2. Visual Structure Map.
3. Main layout and styling explanation.
4. Responsive changes.
5. JavaScript-driven visible states.
6. Assets and fonts identified.
7. Confidence labels and source evidence.
8. Missing information and NOT VERIFIED items.
9. Optional browser checks that would resolve important uncertainty.
