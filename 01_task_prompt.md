# Long-Horizon Task: Production-Ready Payment Processing and Reconciliation Engine

## Prompt to give the model

You are a senior backend engineer working on a fintech platform that processes payments across multiple countries. Your task is to implement a reliable, maintainable payment processing and reconciliation engine in the existing repository.

Use the repository's established architecture and conventions wherever possible. If the repository is empty, use Java 21, Spring Boot 3, and PostgreSQL. This is a backend, DevOps, and infrastructure task only. Do not build a frontend or user interface.

### Goals

Build a provider-independent payment system that supports payment initiation, payment verification, transaction status tracking, asynchronous webhook processing, and automated reconciliation.

### Functional requirements

1. Define a common provider abstraction so additional payment gateways can be integrated without rewriting core payment business logic.
2. Implement payment initiation and verification, including validation of amount, currency, merchant reference, and provider response.
3. Persist payment records and their lifecycle history.
4. Implement webhook endpoints with provider-specific signature verification and strict payload validation.
5. Make webhook processing idempotent. Repeated delivery of the same event must not create duplicate financial effects.
6. Handle duplicate, delayed, and out-of-order events using explicit state-transition rules.
7. Persist webhook events and processing attempts for auditability.
8. Implement safe retry handling for transient provider and infrastructure failures, using bounded exponential backoff.
9. Implement a reconciliation worker that compares internal payment records with authoritative provider status and records discrepancies.
10. Ensure database transactions and concurrency controls protect payment state and financial records.
11. Provide structured operational logging and useful health/metrics instrumentation without logging secrets or sensitive payment data.
12. Provide clear error handling and operational documentation.

### Reliability and security requirements

- Do not treat an HTTP success response as proof that a payment has settled.
- Verify provider signatures before accepting webhook events.
- Enforce uniqueness for provider event identifiers and provider transaction references where appropriate.
- Use database transactions and appropriate locking or atomic update patterns.
- Never allow an invalid state transition to silently overwrite a valid state.
- Treat ambiguous provider responses as unresolved; do not guess a payment outcome.
- Do not retry permanent validation or authentication failures as if they were transient.
- Prevent credentials, tokens, and sensitive payment data from appearing in logs.
- Make processing recoverable after worker or application crashes.
- Use precise decimal arithmetic for monetary values; never use floating-point types for money.

### Technical and delivery requirements

- Follow the repository's language, framework, build system, and coding conventions when an existing project is supplied.
- Include database migrations and safe configuration defaults.
- Include unit, integration, and concurrency tests.
- Provide a reproducible local environment, preferably using Docker Compose where appropriate.
- Document setup, configuration, migrations, test execution, architecture, retry behaviour, reconciliation, and recovery procedures.
- Preserve compatibility with existing data and APIs unless a documented migration is necessary.

### Deliverables

1. Complete backend implementation.
2. Database schema and migrations.
3. Provider abstraction and at least one test/mock provider implementation.
4. Payment and webhook processing workflows.
5. Reconciliation and retry workers.
6. Automated tests, including concurrency and failure-recovery coverage.
7. Container and environment configuration.
8. README and operational documentation.

Before making changes, inspect the repository and summarize its relevant architecture. Then implement the solution in small, coherent steps. Do not claim a requirement is complete unless it is implemented and verified. At the end, report the files changed, design decisions, tests run, test results, known limitations, and any migration or deployment considerations.
