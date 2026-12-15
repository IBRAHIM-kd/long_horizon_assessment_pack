# Independent Verification Plan

## Verification approach

I would assess the implementation using independent tests and controlled simulations rather than relying only on tests written by the model. I would first build the project and start its dependencies in a clean, reproducible environment. I would then run functional, security, concurrency, recovery, reconciliation, and database-integrity checks.

## 1. Build and startup

- Build the application from a clean checkout.
- Start PostgreSQL and any required supporting services.
- Apply migrations to an empty database.
- Start the service and check its health endpoint or equivalent operational readiness signal.
- Confirm configuration fails safely when required secrets are missing or invalid.

Pass condition: The project builds reproducibly, migrations complete, and the service starts with documented configuration.

## 2. Payment lifecycle

- Initiate a payment using valid amount, currency, and merchant reference.
- Verify the request sent to the provider adapter.
- Verify the resulting payment record and initial state.
- Simulate provider success, pending, failure, timeout, and malformed responses.
- Confirm each outcome is mapped to the correct internal state.

**Pass condition:** Payment lifecycle behaviour is correct and an unverified provider response is never treated as settlement.

## 3. Webhook idempotency

- Deliver the same valid webhook repeatedly, including concurrent deliveries.
- Inspect webhook event records, payment records, and any ledger or financial-effect records.
- Repeat with the same event identifier but a different payload.

Pass condition: A repeated event creates no duplicate financial effect. Conflicting reuse of an event identifier is detected and safely rejected or quarantined.

## 4. State transitions and ordering

- Deliver valid events in different orders, including delayed events.
- Attempt transitions that should be disallowed by the payment state machine.
- Verify the system retains a valid state and records rejected or ignored events for audit.

Pass condition: Events cannot cause invalid state regression or an unsupported terminal-state transition.

## 5. Concurrency

- Send simultaneous webhook deliveries for one payment.
- Run multiple workers against the same eligible event.
- Race reconciliation against webhook processing.
- Inspect final payment state and financial records.

Pass condition: Database invariants hold under concurrent execution, with no duplicate financial effects or inconsistent records.

## 6. Failure recovery and retries

- Simulate transient provider errors, network timeouts, and database unavailability.
- Terminate a worker during processing and restart it.
- Verify uncompleted work becomes eligible for safe recovery.
- Confirm exponential backoff is bounded and permanent errors are not retried indefinitely.

Pass condition: Recoverable work is eventually processed, retry limits are respected, and recovery does not duplicate financial effects.

## 7. Reconciliation

- Seed internal records whose statuses differ from a mock provider's authoritative response.
- Run reconciliation.
- Test success, failure, pending, missing, and ambiguous provider responses.
- Verify discrepancies and resolution decisions are auditable.

Pass condition: Reconciliation corrects only outcomes supported by authoritative evidence. Ambiguous outcomes remain unresolved and are surfaced for further action.

## 8. Security and privacy

- Submit webhooks with invalid signatures, malformed payloads, and missing required fields.
- Verify authentication and authorization boundaries for operational endpoints.
- Inspect logs and error responses for secrets, tokens, and sensitive payment data.
- Check that webhook signature verification uses the exact raw request bytes or provider-required canonical representation.

Pass condition: Invalid requests are rejected safely and sensitive data is not exposed.

## 9. Database integrity and migrations

- Apply migrations to an empty database.
- Apply migrations to a representative database containing existing records.
- Test unique constraints, foreign keys, transaction rollback, and indexes.
- Verify migration compatibility and documented rollback or forward-fix strategy.

Pass condition: Migrations preserve existing data and database constraints enforce critical invariants.

## 10. Operational readiness

- Verify health checks, structured logs, metrics, and failure visibility.
- Confirm worker retry and queue/backlog states can be monitored.
- Review deployment configuration for insecure defaults and hard-coded secrets.
- Follow the README from a clean environment.

Pass condition: Another engineer can run, test, deploy, and operate the service using the documentation.

## Independence

The evaluator should use tests or scripts not authored solely by the model. Where practical, use a mock provider controlled by the evaluator so provider responses and failure timing are deterministic.
