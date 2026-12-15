# Verifier Pseudocode

The following pseudocode describes independent checks. It is language-neutral and illustrative, not executable source code.

## Verifier 1 — Duplicate webhook idempotency

text

TEST duplicate_webhook_is_processed_once:
    payment = create_payment(status = PENDING)
    event = valid_success_webhook(payment)

    concurrently submit event 100 times

    stored_payment = load_payment(payment.id)
    effects = load_financial_effects(payment.id)
    events = load_webhook_events(event.provider_event_id)

    ASSERT stored_payment.status == SUCCESS
    ASSERT count(effects) == 1
    ASSERT duplicate deliveries did not create additional effects
    ASSERT event is auditable

    PASS


## Verifier 2 — Conflicting event identifier

text

TEST reused_event_id_with_different_payload_is_detected:
    payment = create_payment(status = PENDING)
    first_event = valid_webhook(event_id = "evt-123", amount = 100)
    conflicting_event = valid_webhook(event_id = "evt-123", amount = 900)

    submit first_event
    submit conflicting_event

    ASSERT first_event is recorded
    ASSERT conflicting payload is rejected or quarantined
    ASSERT payment amount and financial effects are unchanged by conflict
    ASSERT conflict is visible in audit records

    PASS


## Verifier 3 — Invalid state transition

text

TEST delayed_event_cannot_regress_payment_state:
    payment = create_payment(status = SUCCESS)

    delayed_pending_event = valid_pending_webhook(payment)

    submit delayed_pending_event

    stored_payment = load_payment(payment.id)

    ASSERT stored_payment.status == SUCCESS
    ASSERT no financial effect is reversed or duplicated
    ASSERT ignored or rejected event is auditable

    PASS


## Verifier 4 — Concurrent processing

text

TEST concurrent_workers_preserve_invariants:
    payment = create_payment(status = PENDING)
    event = valid_success_webhook(payment)

    make event available to multiple workers
    start workers simultaneously
    wait for all workers to finish

    ASSERT payment reaches the correct final state
    ASSERT count(financial_effects(payment.id)) == 1
    ASSERT no event remains incorrectly marked as completed twice
    ASSERT database constraints remain satisfied

    PASS


## Verifier 5 — Crash and recovery

text

TEST worker_crash_does_not_lose_or_duplicate_event:
    payment = create_payment(status = PENDING)
    event = valid_success_webhook(payment)

    submit event
    force worker termination at a controlled processing boundary
    restart worker

    wait for recovery processing

    ASSERT event is eventually completed or explicitly quarantined
    ASSERT payment outcome matches authoritative event
    ASSERT count(financial_effects(payment.id)) == 1

    PASS


## Verifier 6 — Provider timeout after successful charge

text

TEST timeout_after_provider_acceptance_is_reconciled:
    configure mock provider:
        accept charge
        return timeout to application

    initiate payment
    ASSERT internal payment is not prematurely marked SUCCESS

    configure provider status lookup to return SUCCESS
    run verification or reconciliation

    ASSERT payment becomes SUCCESS only after authoritative verification
    ASSERT financial effect is recorded once

    PASS


## Verifier 7 — Retry policy

text

TEST retries_are_bounded_and_classified:
    configure provider to return transient errors for initial attempts
    then return a successful response

    trigger provider operation
    observe retry schedule and attempt count

    ASSERT delay increases according to configured backoff policy
    ASSERT maximum attempts are not exceeded
    ASSERT success stops further retries

    configure a permanent validation error
    trigger operation again

    ASSERT permanent error is not retried as a transient failure

    PASS


## Verifier 8 — Webhook signature security

text

TEST invalid_signature_is_rejected:
    payment = create_payment(status = PENDING)
    payload = valid_webhook_payload(payment)
    signature = invalid_signature(payload)

    response = submit_webhook(payload, signature)

    ASSERT response indicates rejection
    ASSERT payment remains PENDING
    ASSERT no financial effect is created
    ASSERT rejection is safely logged

    inspect logs
    ASSERT no credentials or sensitive payment data are exposed

    PASS


## Verifier 9 — Reconciliation accuracy

text

TEST reconciliation_uses_authoritative_provider_status:
    payment = create_payment(status = PENDING)
    configure mock provider status lookup to return SUCCESS

    run reconciliation for payment

    stored_payment = load_payment(payment.id)

    ASSERT stored_payment.status == SUCCESS
    ASSERT provider reference matches expected reference
    ASSERT count(financial_effects(payment.id)) == 1
    ASSERT reconciliation result is auditable

    configure provider response as UNKNOWN or unavailable
    run reconciliation again

    ASSERT system does not invent a final payment outcome
    ASSERT discrepancy remains visible for later retry or review

    PASS


## Verifier 10 — Database constraints and rollback

text

TEST database_enforces_critical_invariants:
    apply all migrations to clean database

    insert a payment with a provider reference
    attempt to insert a conflicting duplicate reference

    ASSERT database rejects duplicate where uniqueness is required

    begin database transaction
    write payment update
    force a later operation in the transaction to fail
    inspect database state

    ASSERT incomplete transaction changes were rolled back
    ASSERT foreign key constraints reject invalid references

    PASS


## Verifier 11 — Money precision

text

TEST monetary_values_use_exact_decimal_arithmetic:
    create payments with currencies having different supported minor-unit rules
    perform supported amount calculations
    serialize and persist the amounts
    reload and compare values

    ASSERT no binary floating-point rounding drift exists
    ASSERT currency precision rules are enforced
    ASSERT invalid precision is rejected or handled by documented rules

    PASS
