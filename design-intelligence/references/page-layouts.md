# Page Layout Architecture

## Principle

Every page has a purpose. Do not reuse one layout for every page without reason.

## Page Registry

Maintain a registry of pages with:

- Page name and route.
- Purpose.
- Primary user and role.
- Main workflow.
- Components used.
- Layout type.
- Navigation relationships.
- Responsive behavior.
- Verification checklist.

## Page Purpose Map

For each page, state in one sentence why it exists and what the user should accomplish.

## Layout definitions

Define distinct layouts for distinct purposes, for example:

- Dashboard / overview.
- List / table.
- Detail / record.
- Form / create-edit.
- Settings.
- Report.
- POS / transaction.
- Public storefront.

Do not force one layout onto all of them.

## Navigation

- Define primary, secondary, and contextual navigation.
- Keep navigation depth shallow for frequent tasks.
- Provide clear way back.
- Show current location.

## Responsive behavior

- Define behavior for desktop, tablet, and 375px mobile.
- Test each page at each size.
- Do not hide critical actions on mobile without an alternative.

## Verification

Each page gets its own checklist (verification.md). One page passing does not mean the whole app passes.

## Understanding an existing page from source

Before proposing a layout change, reconstruct the current page from its markup/templates, styles, JavaScript, configuration, and assets. Build a Visual Structure Map showing hierarchy and layout relationships. Screenshots are optional confirmation, not a prerequisite. Use `code-to-visual-reconstruction.md` and `css-structural-visualization.md`; label source-inferred details separately from browser-confirmed rendering.
