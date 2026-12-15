# Scoring Rubric and Completion Criteria

## Weighted scoring

| Category | Weight | What is assessed |
|---|---:|---|
| Functional correctness | 20% | Payment initiation, verification, status lifecycle, provider abstraction |
| Idempotency and concurrency | 20% | Duplicate events, concurrent workers, race conditions, database invariants |
| Failure recovery | 15% | Crashes, timeouts, retries, restart recovery |
| Security | 15% | Signature verification, validation, secrets handling, safe logs |
| Database integrity | 10% | Migrations, uniqueness, foreign keys, transactions, rollback |
| Reconciliation accuracy | 10% | Provider comparison, discrepancy handling, ambiguous outcomes |
| Automated tests | 5% | Useful unit, integration, and concurrency coverage |
| Documentation and reproducibility | 5% | Setup, configuration, deployment, operations, repeatable build |
| Total | 100% | |

## Passing standard

A suggested passing score is 80%, provided no critical failure condition occurs.

## Completion checklist

- [ ] Project builds from a clean checkout.
- [ ] Dependencies start using documented steps.
- [ ] Database migrations work on an empty database.
- [ ] Existing data is preserved by applicable migrations.
- [ ] Payment lifecycle behaves correctly.
- [ ] Webhook signatures are verified.
- [ ] Duplicate events do not duplicate financial effects.
- [ ] Invalid state transitions are prevented.
- [ ] Concurrent workers preserve database invariants.
- [ ] Transient failures recover with bounded retries.
- [ ] Permanent failures are not retried indefinitely.
- [ ] Reconciliation uses authoritative provider evidence.
- [ ] Ambiguous outcomes remain unresolved and visible.
- [ ] Sensitive information is not exposed in logs.
- [ ] Independent tests pass.
- [ ] Documentation is sufficient for another engineer to run and operate the service.

## Final evaluation statement

I would consider the task complete only when the implementation passes independent functional, security, concurrency, database-integrity, and failure-recovery checks. I would not rely solely on the model's own test suite. The most important acceptance criteria are financial correctness, prevention of duplicate financial effects, safe recovery after failures, and traceable reconciliation decisions.
