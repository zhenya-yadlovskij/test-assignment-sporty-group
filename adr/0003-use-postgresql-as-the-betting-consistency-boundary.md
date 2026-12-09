# ADR-0003: Use PostgreSQL as the betting consistency boundary

- Status: accepted
- Date: 2026-12-09
- Originating change: `build-f1-betting-backend`

## Context

The service must deduct stakes without overspending, resolve every accepted bet when an outcome is recorded, credit winners without duplicate payouts, and preserve successful request behavior after restart. Concurrent placement, shared-user updates across events, and repeated or conflicting outcome submissions make separate read/write steps unsafe. The user approved PostgreSQL and synchronous atomic processing.

## Considered Options

- One relational consistency boundary with explicit transactions, row locks, constraints, and durable request results.
- Read-then-update persistence guarded only by in-process locks.
- Optimistic retries for every account and event update.
- Separate services with asynchronous settlement and distributed coordination.

## Decision

Store users, event/participant snapshots, quotes, bets, successful placement receipts, and outcomes in PostgreSQL. Use Flyway for versioned schema and one-time user initialization, and Spring JDBC for explicit transactional SQL.

Make a placement's pending bet, stake debit, and immutable successful response one transaction. Make outcome recording, all affected bet statuses, and all winning credits another single transaction. Record an event's outcome only once. Store quotes before returning them and preserve accepted odds on bets.

At `READ COMMITTED`, monetary operations lock one event first and then affected users in ascending database-ID order. Never acquire a second event lock after user locks. Recheck a user's placement key after acquiring its lock; serve an existing successful receipt before new-placement expiry or closure checks. Uniqueness and foreign-key constraints reinforce the application rules.

Use exact `BigDecimal`/`NUMERIC(19,2)` EUR arithmetic with explicit validation rather than floating point or silent rounding. Roll back the complete operation on storage-range, timeout, or execution failure. Do not treat Java process locks as sufficient protection across instances.

## Consequences

- Good: Monetary changes, outcome closure, and retry receipts share a commit boundary and survive restart.
- Good: Event serialization prevents accepted bets escaping settlement; user serialization prevents cross-event lost updates and overspending.
- Good: Duplicate successful requests can be replayed without repeated financial effects, even when the original quote or event state has changed.
- Bad: Hot events and users serialize, and synchronous outcome processing grows with the event's bet count.
- Bad: Lock ordering, transaction scope, and checked monetary limits require careful implementation; a range conflict leaves the whole event unsettled rather than partially paying it.
- Bad: Persisted quotes and successful response receipts require a future retention policy that preserves replay guarantees.
- Follow-up: Prove the invariants with real PostgreSQL concurrency and rollback tests; revisit asynchronous processing only through a separately specified change.
