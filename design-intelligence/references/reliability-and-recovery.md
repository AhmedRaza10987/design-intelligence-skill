# Reliability and Recovery

## Consider

- Timeouts.
- Failed requests.
- Lost connections.
- Duplicate submissions.
- Expired sessions.
- Interrupted uploads.
- Partial operations.
- Retry safety.
- Preserved form inputs.
- Unknown operation results.

## Rules

- Never display a successful payment, refund, sale, stock update, or order before confirmation.
- Preserve user input when a request fails.
- Make retries safe (idempotent where possible).
- Show clear status when the result is unknown.
- Do not silently retry destructive operations.
- Do not add offline transactions or background synchronization without a separate architecture and security review.

## Recovery patterns

- Retry button with clear status.
- Save draft inputs.
- Re-authenticate on session expiry without losing work where possible.
- Show what succeeded and what failed in a partial operation.
- Provide a clear path to support or escalation.