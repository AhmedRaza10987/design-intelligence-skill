# Illustrative Example: Operate-Mode Inventory Dashboard

> **Illustrative example only.** This walkthrough demonstrates how the universal skill can be applied. It is not a live project audit, production implementation, Phase 6 integration test, or benchmark result. The product, users, data, and outcomes below are fictional.

## Scenario

A small retail business wants an inventory dashboard that helps staff identify low-stock items and take safe replenishment actions.

**Experience mode:** Operate.

The main job is to monitor operational information and act on it. The dashboard should support quick scanning, useful information density, clear status, and safe repeatable actions—not marketing-style persuasion.

## 1. AUDIT — inspect before proposing

A real audit would inspect the current dashboard, design system, data contracts, user roles, and inventory workflows before recommending changes.

For this illustrative scenario, assume the audit discovers:

| Area | Example finding | Evidence status |
|---|---|---|
| Stock overview | Staff cannot quickly distinguish low stock from healthy stock. | FICTIONAL SCENARIO INPUT |
| Product table | Product, SKU, available quantity, and reorder threshold are spread across separate views. | FICTIONAL SCENARIO INPUT |
| Replenishment | A reorder action needs supplier and quantity details. | FICTIONAL SCENARIO INPUT |
| Existing design system | Actual tokens and shared table components have not been inspected. | NOT VERIFIED |

A real agent must replace these scenario inputs with inspected evidence. It must not present them as facts about the user's repository.

## 2. PLAN — propose a focused dashboard

### Proposed information hierarchy

| Position | Content | Purpose |
|---|---|---|
| Top | Page title, location selector, last-updated status | Establish context |
| Summary row | Total SKUs, low-stock items, out-of-stock items, pending purchase orders | Fast operational scan |
| Main area | Searchable inventory table with stock status | Find and compare items |
| Side/detail area | Selected product, supplier, reorder threshold, recent stock movement | Support a decision |
| Action | Create purchase order | Start replenishment with clear details |

### Example table structure

| Product | SKU | Available | Reorder at | Status | Action |
|---|---|---:|---:|---|---|
| Cotton T-shirt | CT-104 | 4 | 10 | Low stock | Review |
| Denim Jeans | DJ-220 | 0 | 8 | Out of stock | Review |
| Canvas Tote | TB-031 | 26 | 8 | Healthy | View |

The values are fictional and exist only to make the example understandable.

### Safety and UX decisions

- Keep stock status visible in both text and visual form; do not rely on color alone.
- Make search, filtering, and sorting easy to reach.
- Show when inventory data was last updated.
- Opening a reorder flow should show product, supplier, quantity, and expected consequences before submission.
- Do not claim that an order was placed until the system confirms it.

### Selective reference loading

Load only the current references that match this work:

- `references/workflow-and-ux-principles.md` — task flow, friction, decision-making, and operational efficiency.
- `references/page-layouts.md` — page hierarchy and layout.
- `references/component-architecture.md` — shared table and component reuse.
- `references/accessibility.md` — accessible status, controls, and responsive behavior.
- `references/verification.md` — evidence and workflow checks.

Do not load every reference. For this example, `references/component-states.md` is not needed unless the audit expands to detailed component-state behavior. These are current post-Phase-4 filenames.

### Approval gate

Present the findings, proposed hierarchy, risks, and checks to the project owner. **Do not edit project files until the owner explicitly approves the plan.**

For this illustrative walkthrough, assume the owner approves only the inventory overview and searchable table. The supplier ordering workflow remains out of scope.

## 3. APPROVAL — record the boundary

Approved scope in this example:

- Inventory summary row.
- Searchable inventory table.
- Visible stock status and last-updated information.

Not approved:

- Purchase-order submission.
- Supplier management.
- Changes to stock calculation or inventory persistence.

Approval of the dashboard layout does not authorize changes to business logic or data behavior.

## 4. IMPLEMENT — make only the approved changes

A real implementation would first reuse the existing design tokens, table component, navigation, and data contracts discovered during audit.

Illustrative component outline:

```text
InventoryDashboard
├── DashboardHeader
├── InventorySummary
├── InventoryFilters
└── InventoryTable
    ├── ProductCell
    ├── StockStatus
    └── RowActions
```

This outline is a conceptual example, not source code or proof that these components exist in a real project. Implementation must stay within the approved scope and preserve existing business rules.

## 5. VERIFY — report evidence honestly

A real verification pass would check:

- Summary values against the approved inventory data source.
- Search and filters across matching and empty results.
- Clear stock status without color-only meaning.
- Keyboard access and screen-reader labels.
- Responsive table behavior on supported screen sizes.
- No purchase-order or stock-persistence behavior changed outside approval.
- Complete user workflow from opening the dashboard to locating a low-stock item.

| Check | Example result |
|---|---|
| Source structure reviewed | INFERRED FROM CODE (UNRENDERED), if only source was inspected |
| Dashboard rendered in a browser | NOT VERIFIED in this illustrative document |
| Search behavior exercised | NOT VERIFIED |
| Keyboard and screen-reader checks | NOT VERIFIED |
| Inventory data accuracy | NOT VERIFIED |
| Purchase-order behavior | NOT IN SCOPE |

Do not convert a planned check into a passed check. Do not invent timing, quality, token, or benchmark numbers.

## What this example demonstrates

- **Operate mode:** prioritize scanability, useful information density, and safe operational actions.
- **Selective loading:** use only relevant current references.
- **Approval protection:** implementation stays inside the explicitly approved scope.
- **Evidence honesty:** source inference is not runtime confirmation, and unperformed checks remain NOT VERIFIED.
- **No benchmark claim:** this document is an illustrative walkthrough, not Phase 6 evidence.
