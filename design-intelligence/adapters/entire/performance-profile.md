# Entire Performance Profile (Adapter)

## Targets

- Low-end Android devices in Pakistani retail environments.
- Slow 3G and unstable internet common in shops.
- 80mm receipt printing must be fast.

## Priorities

- POS transaction speed is the top priority.
- Accounting and inventory screens must remain responsive on slow networks.
- Customer storefront must load acceptably on mobile data.

## Constraints

- No Composer, no autoloader; PHP include overhead matters.
- Dual DB connections (mysqli + PDO) on every request.
- Legacy jQuery + Bootstrap on admin pages.
- Tailwind build step for customer pages.

## Rules

- Do not block the main task on non-essential assets.
- Preserve prepared statements and escaping (security over speed).
- Test on low-end devices and slow networks where possible.
- Label measurements as Measured / Calculated / Estimated / Not Verified.
- Do not add heavy libraries without approval.