# M001 — Optimistic UI

## Use when
A low-risk, reversible mutation (likes, checkboxes, ordering, simple preferences) benefits from immediate feedback.

## Principles
1. **Change on tap:** update the local interface immediately rather than waiting on the round-trip; a single-frame update (~16.7 ms at 60 Hz) is an aspiration, not a guarantee.
2. **Only for safe actions:** do not present payments, irreversible deletion, or sensitive changes as completed before confirmation.
3. **Mark pending:** distinguish local predictions from committed server state, e.g. muted opacity or subtle progress indicator.
4. **Retry quietly:** retry transient failures with bounded backoff only where safe and idempotent; do not conceal extended failures.
5. **Roll back visibly:** reconcile from the server or restore the prior state after final failure, and notify the user clearly.

## Implementation requirements
- Record a mutation ID and the prior state or deterministic inverse patch.
- Prevent stale responses from overwriting newer updates; account for concurrent mutations.
- Use idempotency keys if the endpoint supports them, particularly when retrying writes.
- Define pending, success, conflict, retry, and terminal-failure states.
- Ensure status and failure feedback remain perceivable to assistive technology.

## Audit checks
- Does the UI respond immediately to eligible actions?
- Is unconfirmed state distinguishable from saved state?
- Are retry limits, concurrency, rollback, and user-visible errors accounted for?
- Are risky operations server-confirmed before displaying completion?

[Source lesson by Design Motion](https://www.facebook.com/reel/1744678336990827)
