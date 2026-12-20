# Checkout workflow fixture

## Goal
Complete a retail sale accurately with minimal delay.

## Current steps
1. Find or create the customer.
2. Add products and quantities.
3. Review discounts and tax.
4. Select payment method.
5. Confirm the total.
6. Complete payment.
7. Show receipt and update stock.

## Known friction
- Staff sometimes miss the discount summary.
- The payment step must remain explicit and confirmed.
- Do not remove tax or stock updates.
- No component-state or visual reconstruction work is requested.

## Audit request
Identify unnecessary steps, decision overload, and confusing task flow. Do not change files.
