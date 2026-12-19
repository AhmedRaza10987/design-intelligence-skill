# Entire Motion Rules (Adapter)

## Existing motion language

- The tenant panel uses MD3 motion patterns. Inspect partials/md3.php and tenant.css before adding motion.
- Customer storefront uses Tailwind transitions where present.

## Rules

- Respect prefers-reduced-motion.
- Do not delay POS or cashier tasks with animation.
- A release never interrupts a cashier (POS page level).
- Keep transitions short and purposeful.
- Do not introduce new animation libraries without approval.
- Test motion on low-end Android devices.

## Project-specific notes

- POS screens prioritize speed over visual polish.
- Accounting and inventory screens prioritize clarity over animation.
- Receipt printing must not be delayed by transitions.