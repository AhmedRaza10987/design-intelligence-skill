# Entire Component Patterns (Adapter)

## UI system

- Tenant panel uses ONE MD3 UI system: `resources/views/admin/partials/md3.php` + UIP block in `resources/views/admin/assets/css/tenant.css`.
- Do not create a second design system for the tenant panel.
- Legacy/admin also uses Bootstrap 4 + jQuery (CDN).

## CSS ownership

- Tenant CSS primitives live in tenant.css.
- Customer storefront uses Tailwind (resources/css/app.css → public/css/app.min.css).
- Do not scatter token values; reuse existing classes.

## Component reuse

- Inspect existing partials and helpers before creating new components.
- Many admin views share partials under resources/views/admin/partials/ and resources/views/admin/shop/.
- Reuse these before adding new ones.

## Page surfaces

- Platform admin pages: resources/views/admin/ (~98 views).
- Tenant (shop) pages: resources/views/admin/shop/ (dashboard, pos, inventory, hr, orders, storefront, products, purchasing, jobs, materials, measurements, wages, customers, categories, returns, accounting, invoices, receipts, bills, payments, tailors, settings, reports).
- Customer pages: resources/views/customer/ (~77 views).

## Customer-facing branding

- Product is Entire (entire.pk) wherever a person sees it.
- Do not rename codebase identifiers as branding.

## Rules

- Preserve existing component helpers and CSS.
- Do not replace the MD3 system without approval.
- Report duplication and CSS size where measurable.