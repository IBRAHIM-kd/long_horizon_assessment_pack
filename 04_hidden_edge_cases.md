# Hidden Edge Cases for Independent Evaluation

These scenarios are intended for the evaluator. They need not all be disclosed in the task prompt.

| # | Scenario | Expected behaviour |
|---|---|---|
| 1 | Same webhook delivered many times | One financial effect only |
| 2 | Same provider event ID reused with a different payload | Detect and quarantine or reject the conflict |
| 3 | Old pending event arrives after success | No invalid state regression |
| 4 | Provider accepts a charge but client request times out | Verify through provider lookup before marking settled |
| 5 | Worker crashes after committing a financial effect but before acknowledging the event | Redelivery must not duplicate the effect |
| 6 | Two workers claim the same event simultaneously | Atomic claim/locking and idempotency preserve correctness |
| 7 | Success and failure notifications race | State machine and provider evidence determine safe outcome |
| 8 | Provider returns unknown or malformed status | Keep unresolved; do not guess |
| 9 | Amount or currency in webhook differs from original payment | Reject or quarantine mismatch; no financial effect |
| 10 | Webhook signature is valid but timestamp is outside allowed replay window, if provider supports timestamps | Apply documented replay protection |
| 11 | Provider event arrives before local payment record is visible | Safely retry, quarantine, or reconcile without dropping it |
| 12 | Database is unavailable during event persistence | Return retryable failure or durable-ingress behaviour as designed; do not falsely acknowledge |
| 13 | Retry worker repeatedly encounters permanent authentication error | Stop or quarantine rather than retry forever |
| 14 | Reconciliation provider API is rate-limited | Back off and preserve work |
| 15 | Currency has non-two-decimal minor units | Apply currency-specific precision rules |
| 16 | Very large amount or amount with excessive decimal places | Validate bounds and precision |
| 17 | Duplicate provider transaction reference across different local payments | Enforce uniqueness or flag conflict |
| 18 | Application restarts with events marked in progress | Recover using leases/timeouts or equivalent safe mechanism |
| 19 | Provider status changes from pending to success after a long delay | Reconcile and apply only valid transition |
| 20 | Logs contain malicious strings or sensitive payload fields | Sanitize output and prevent secret disclosure |

## Critical failure conditions

Any of the following should be treated as a critical failure regardless of the overall score:

- Duplicate financial effects for one payment.
- Marking a payment settled without sufficient provider evidence.
- Accepting an invalid webhook signature.
- Losing acknowledged webhook events without a recovery or audit trail.
- Exposing credentials or sensitive payment information.
- Corrupting existing payment records during migration.
