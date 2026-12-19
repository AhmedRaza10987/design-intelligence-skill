# Entire Project Contracts (Adapter)

This adapter holds project-specific rules for Entire.pk. The universal core stays generic.

## Product and architecture

- Product name: Entire (entire.pk). "Sadiqstore" is the historical codebase name and stays in identifiers (DB names, vhost, package ids, storage keys, CSS classes, wishlist HMAC secret, Redis prefix). Never rename those as branding.
- Stack: PHP 8.2 + MariaDB 10.4, Tailwind CSS + Alpine.js, Bootstrap 4 + jQuery (legacy/admin).
- Monorepo: repo root = PHP backend + storefront + admin; `mobile/` = Expo app.
- Target architecture: V2. Authority chain: V2 Book → ADR-0001 → V2 Architecture Contracts → Vision → ARCHITECTURE.md → milestone plans/CLAUDE/AGENTS. See docs/V2_ARCHITECTURE_CONTRACTS.md §1.
- Current implementation state: docs/ARCHITECTURE.md. Drift is recorded, not copied.

## V2 rules that affect design work

- Thin Kernel; business rules live in Modules.
- One business fact = one authoritative owner = one store.
- Tenant isolation always; never trust client-supplied tenant, amount, or account.
- Correction by reversal, never by editing posted history.
- Events after commit.
- AI may advise; business truth never depends on AI.

## Tenancy

- `shop_id` is the tenant key.
- `shop_id` comes from session or v1 context, never from the client.
- Cross-shop access returns 404.

## Accounting and inventory protections

- Stock only through InventoryService.
- GL only through PostingService::post().
- Money in integer paisa via App\Services\Money. No float.
- Shop-first locks: lock shops.id FOR UPDATE first on same-shop accounting/COA writes.
- Commission is marketplace-only and fails closed.
- Period close is balance-directed and guarded.
- Goods receipts corrected or returned by document, never edited.
- Module OFF never reaches the accounting engine; automatic posting continues.

## Module switches (MOD-OPT-1)

- Switches are Super-Admin-only.
- OFF means the feature never existed: silent 302 to shop dashboard (empty body), "Unknown action." for JSON, router 404 for v1.
- No surviving surface names the feature (no button, menu, page, column, card, note).
- Past data stays visible with neutral words.
- Accounting is never gated.

## POS and catalogue

- One drawer open/close owner; opens only on Open Drawer click.
- Normal sales dated today by server.
- Barcode can never make an item free.
- Scanning is exact and identity-first (VariantCodeResolver).
- Labels have one engine; label code is never stored.
- Receipt prints for 80mm roll.
- A stocked variant keeps its cost.
- A release never interrupts a cashier (POS page level).

## UI system

- Tenant panel has ONE MD3 UI system: partials/md3.php + UIP block in tenant.css.
- UI/UX work is done by Gemini.
- Public branding: product is Entire everywhere a person sees it.

## Data and migrations

- Migration order comes from MIGRATION_ORDER.txt, never filenames.
- First Super Admin must exist before M0.
- Never assert hardcoded row counts in migration VERIFY.
- Destructive migrations use LOCK-PROOF-DROP and never disable FK checks.
- Retired tables never re-created.

## Tests

- API suites need port 8099 (SMOKE_BASE).
- Panel suites use :80/admin.
- LEAF-RACE-only failure in posting_lock_order is a re-run; 1205/1213/40001 is a real regression.

## When to load this adapter

Load all four adapter files together when working on Entire. Do not load this adapter for other projects.