# CSS Structural Visualization

## Purpose

Turn a page's HTML and CSS into a clear map of its visual structure. The goal is to understand the whole page: what contains what, what sits beside what, what has priority, and how the layout changes across screen sizes.

This is source analysis, not a screenshot recreation. A screenshot is optional.

**Workflow boundary: this map supports AUDIT and PLAN only. CSS analysis, inferred layout relationships, and confidence labels are not visual proof and cannot satisfy the VERIFY gate. VERIFY requires separate checks of the running interface and relevant workflows. If those checks are unavailable, mark the affected items NOT VERIFIED.**

## Inputs

Use the available:

- HTML, templates, and component markup.
- CSS, Sass/Less sources, CSS modules, and imported styles.
- Design tokens and theme configuration.
- JavaScript that changes structure or styling.
- Fonts, icons, and image assets.
- Page routes and representative data.

List missing inputs. Do not treat missing CSS or assets as if they were inspected.

## Build the structure map

Create a hierarchy from the outer page to the smallest meaningful regions:

- Application or page shell.
- Header, top bar, side navigation, footer, and global overlays.
- Main content regions and section groups.
- Cards, forms, tables, lists, charts, and other content structures.
- Controls and their labels, helper text, and feedback.
- Repeated components and their variants.

For each region, record when relevant:

| Field | What to identify |
|---|---|
| Parent | The element or component that contains it |
| Children | Its important content and controls |
| Layout | Normal flow, flex, grid, columns, or another layout |
| Position | Static, relative, absolute, fixed, or sticky |
| Size | Width/height constraints, min/max sizes, and overflow |
| Spacing | Padding, margin, gap, and alignment |
| Appearance | Background, border, radius, shadow, typography |
| Responsive rule | What changes at each relevant breakpoint |
| Behavior | What JavaScript changes or controls |
| Evidence | Source file and relevant selector/component |

Do not produce a huge dump of every DOM node. Group repeated or decorative elements when they do not change the page's structure or task.

## Trace the CSS relationships

For each major region:

1. Find its markup and parent/child relationships.
2. Find all relevant selectors and imported style sources.
3. Resolve conflicting declarations using the full cascade, not specificity alone.
4. Follow inherited values and CSS custom properties to their definitions.
5. Identify active media and container queries for the viewport assumptions.
6. Include pseudo-elements, pseudo-classes, generated content, and relevant animations.
7. Identify framework classes or generated styles that contribute to the result.
8. Note rules that appear overridden, unused, or conditional only when there is enough evidence.

Do not claim a CSS rule is unused just because it was not found in one page. It may be used elsewhere or applied dynamically.

## Map layout and visual priority

Describe relationships in plain language:

- Which region spans the page?
- Which regions are side-by-side?
- Which content is nested inside another region?
- What is the primary content versus supporting content?
- Which actions are visually prominent?
- Which regions scroll independently?
- Which elements stay visible while scrolling?
- Which items overlap or appear above others?
- Where can content wrap, shrink, scroll, or disappear?

Explain the likely reading order and action hierarchy. Do not infer business priority from visual size alone; check labels, workflows, and user goals.

## Responsive structure map

Do not assume the desktop layout simply scales down.

For each relevant breakpoint or container condition, state:

- Regions that remain, move, stack, collapse, or disappear.
- Navigation changes.
- Column and grid changes.
- Text wrapping and overflow behavior.
- Actions that move or become less visible.
- Fixed/sticky elements that change behavior.
- Any critical action that becomes inaccessible.

If the exact viewport is unknown, state the viewport assumption. If no breakpoint is defined, say that no explicit breakpoint was found in the inspected source; do not invent one.

## Dynamic structure map

Use JavaScript and component state to identify:

- Conditional sections.
- Menus, dialogs, drawers, tabs, accordions, and popovers.
- Loading, empty, populated, error, and success regions.
- Role- or permission-dependent content.
- State changes that alter dimensions, order, visibility, or emphasis.

Describe the trigger and visible result. If the trigger depends on an unobserved server response or user permission, mark it as inferred or unknown.

## Recommended output

Use a compact map such as:

```text
Page
├── Header [full width, sticky — source evidence]
├── Sidebar [left column, fixed width]
└── Main [remaining width, vertical scroll]
    ├── Page title [heading + primary action]
    ├── Filter row [responsive wrap]
    └── Content grid [3 columns → 1 column on narrow view]
```

Then add a short explanation of the important CSS relationships and the source files that support the map.

The example is illustrative only. Derive every region and relationship from the project.

## Confidence rules

- **High:** markup, relevant styles, assets, and responsive rules are available and agree.
- **Medium:** one or more dependencies are missing, but the main structure is supported.
- **Low:** the map depends on assumptions or incomplete files.
- **NOT VERIFIED:** browser-specific rendering, runtime-only data, or exact pixels have not been checked.

Always distinguish source-inferred structure from browser-confirmed rendering. A text map is useful even when browser inspection is unavailable.

## Safety and scope

- Read and map before editing.
- Do not refactor CSS as part of visualization.
- Do not add packages or change build tooling without approval.
- Preserve existing architecture and behavior.
- Report possible duplication or conflicts as findings; do not silently fix them.
