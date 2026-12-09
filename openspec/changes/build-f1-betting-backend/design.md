## Context

The [proposal](proposal.md) introduces three betting operations in a repository that currently contains workflow tooling but no application. The user approved one Spring Boot application, PostgreSQL, an embedded mock integration, and future external integrations behind an **F1 provider** boundary. There are no files under `adr/`, so there are no accepted architectural decisions or supersession chains constraining this design.

The user subsequently requested Strapi REST conventions as the API specification. This means a documented subset of Strapi 5 request, response, and query conventions implemented in Java; it does not introduce Strapi CMS, Node.js application code, or generic CRUD. Behavior specifications have not been authored yet; the contract choices below must be captured in those specifications before implementation.

### Approved container boundaries

```mermaid
flowchart LR
    Client["API caller"]

    subgraph Backend["F1 Betting Backend"]
        API["Spring Boot application<br/>REST API + embedded mock provider"]
        DB[("PostgreSQL")]
    end

    Future["Future external F1 APIs"]

    Client -->|"List events, place bets, submit outcomes"| API
    API -->|"Persist quotes, users, bets and outcomes"| DB
    API -.->|"Future provider adapters — not implemented yet"| Future
```

- The application and database are the two runnable containers; the mock adapter is an in-process component.
- All monetary changes and outcome recording share one PostgreSQL transaction boundary.
- External APIs are future dependencies only, not services required to run this change.
- Assumptions: a small assignment dataset, trusted supplied user IDs and outcomes, and no existing production data to migrate.

## Goals / Non-Goals

**Goals:**

- Deliver event discovery, **Single bet** placement, and **Settlement**, with durable balances and retry/concurrency safety.
- Keep provider models, HTTP envelopes, persistence details, and betting rules separated.
- Preserve the accepted **Odds quote** and calculate an exact EUR **Payout**.
- Supply reproducible mock event/driver data, runnable local infrastructure, and executable acceptance coverage.

**Non-Goals:**

- Live provider integrations, cross-provider event deduplication, streaming ingestion, or a provider-management API.
- Authentication, registration, deposits, withdrawals, balance/history endpoints, general CRUD, or correcting a recorded winner.
- A complete Strapi implementation: publication workflows, localization, arbitrary query operators, field selection, relation population, and Strapi plugins are excluded.
- Distributed messaging, independently deployed microservices, and asynchronous or partially committed outcome processing.

## Decisions

### 1. Pin a current Java stack, not an LTS-only stack

Use Eclipse Temurin **27.0.1.1+4**, Java compiler release **27**, Spring Boot **4.2.0**, and a Maven Wrapper pinned to **3.10.2**. Disable preview features. Use Spring MVC, Bean Validation, Spring JDBC, the PostgreSQL driver, Flyway, and JUnit/Testcontainers. Spring Boot dependency management controls compatible library versions; PostgreSQL 18 is the database baseline, with an exact image patch/digest pinned during implementation.

As checked on 2026-12-09, Adoptium identifies Java 27 as its latest GA feature release and supplies the selected patch. Spring Boot 4.2.0 documents Java 27 support. Maven Central lists 3.10.2 as a non-prerelease version; do not select the newer-looking Maven 4 release candidate.

The host currently has Java 17 and no Maven. Provide a Java 27 multi-stage Docker build and Maven Wrapper; local non-container builds require installing the pinned JDK. Verify actual image availability and run a dependency-resolution/build smoke test during implementation; documentation compatibility is not a claim that the build has already run.

**Alternatives:** Java 25 LTS has a longer support horizon but does not satisfy the user's latest-Java direction. Early-access Java and Maven release candidates add avoidable instability. Gradle would also work, but Maven was approved.

### 2. Use a single application with ports and adapters

Keep one Maven application, organized into API, application, domain, and adapter packages:

- API controllers bind Strapi-style transport DTOs, validate request shape, and map errors.
- Application services coordinate catalog access, placement, and outcome processing through transactions.
- Domain types implement money, quote validity, betting eligibility, and winnings without importing Spring, JDBC, or provider DTOs.
- Persistence adapters implement repository ports using explicit SQL through Spring JDBC.
- The **F1 provider** adapter translates source sessions and drivers into application-owned records.

Use an injected UTC `Clock` and an injectable odds generator. This permits deterministic boundary tests without replacing PostgreSQL transaction behavior with mocks.

**Alternatives:** Controllers calling an upstream client directly would leak provider contracts into betting. Multiple deployable services would require distributed monetary coordination for no assignment benefit. JPA is viable, but explicit SQL makes row-lock order and monetary updates easier to inspect than implicit ORM flush behavior.

### 3. Separate provider identity from public betting identity

The **F1 provider** port supplies normalized sessions and participants, not provider HTTP responses. The initial fixture-backed adapter is selected by configuration and includes multiple years, countries, and session types, plus finished and unfinished events. Event and driver fixtures are fixed; odds are generated separately and randomly.

Assign each **F1 event** an application-owned UUID `documentId` and retain a unique `(providerKey, externalSessionId)` mapping. Each event participant also has a UUID `documentId`, an external driver key scoped to that event, `fullName`, and `driverNumber`. The number is displayed as required but is not assumed to be a globally unique driver identity. Bet and winner references use the participant's public document ID.

Load the mock catalog at startup before readiness. Catalog listing obtains normalized provider candidates, imports missing snapshots, then applies application-level filters, stable ordering, and pagination to the persisted representation. Import is insert-only for existing event/participant identities in this change: it never resets outcomes, changes the selections underlying issued quotes, or overwrites balances. Resolve concurrent imports through database uniqueness constraints. Future metadata-refresh policies are separate work.

Perform provider calls before opening database write transactions. Bet placement and **Settlement** use persisted snapshots and do not call a provider while holding monetary locks. Adding a live adapter changes integration code and configuration, not the domain or operation contracts. Supporting simultaneous sources or reconciling duplicate real-world events is not promised.

**Alternatives:** Upstream IDs as public IDs create collisions and couple clients to provider migrations. Live provider lookups on every monetary operation make upstream outages part of the balance transaction. A global driver-identity service is unnecessary when wagers refer to event-specific selections.

### 4. Implement an explicit Strapi-style REST subset

Expose only these three business routes:

| Method and route | Input | Success |
| --- | --- | --- |
| `GET /api/events` | Optional filters and page pagination | `200`, event documents and pagination metadata |
| `POST /api/bets` | `Idempotency-Key` header and `data` containing `userId`, `eventId`, `driverId`, `quoteId`, and EUR `amount` | `201`, immutable placement receipt |
| `POST /api/event-outcomes` | `data` containing `eventId` and `winnerDriverId` | `201` initially; `200` for the same recorded winner |

Use Strapi 5's flattened `data` shape, not the older `data.attributes` nesting. Top-level resource documents have a numeric `id` and stable string `documentId`; client references use `documentId`, never the numeric convenience ID. All supplied ID fields reference application-owned document IDs. An event contains its session type, season year, country, name, start/end timestamps, betting status, and inline **Driver market**. Each selection includes the driver's name, number, document ID, and a quote with document ID, odds, issuance time, and expiry.

Write bodies are wrapped in `{"data": {...}}`. Single-resource successes use `{"data": {...}, "meta": {}}`; listing uses a `data` array and `meta.pagination`. Timestamps are UTC ISO-8601 strings and money is serialized as decimal strings.

Supported list filters are `filters[sessionType][$eq]`, `filters[year][$eq]`, and `filters[country][$eq]`. Combine them with implicit AND. `$eq` is an exact match against the canonical session-type/country values returned by the API; year is an integer season year. Unknown well-formed values yield an empty result. Invalid values, duplicate parameters, unknown fields/operators, and unsupported query features return `400`; do not bind arbitrary query expressions into SQL.

Use page pagination only: `pagination[page]` defaults to 1 and `pagination[pageSize]` to 25, capped at 100. Following Strapi's documented conversion, empty values use defaults and values below 1 clamp to 1; non-integer values fail validation. Always return `page`, effective `pageSize`, `pageCount`, and `total`. Empty results have `pageCount: 0`; an out-of-range page returns an empty array while preserving the total. Order by start time and then document ID so page boundaries are stable for an unchanged catalog. Offset pagination, configurable sorting, and `withCount` are not supported.

The **Driver market** is always embedded because it is required by the assignment; clients do not need `populate`. This and the restricted query grammar are intentional differences from general Strapi content APIs, not claims of complete compatibility. Publish an OpenAPI contract for these concrete application routes during implementation; Strapi documentation supplies conventions, not a ready-made F1 betting schema.

Errors use `{"data": null, "error": {"status": 409, "name": "ConflictError", "message": "...", "details": {"code": "EVENT_SETTLED"}}}`. Map malformed input to `400`/`ValidationError`, missing users/events/selections/quotes to `404`/`NotFoundError`, and state conflicts to `409`/`ConflictError`. Conflict codes distinguish expired quotes, insufficient funds, closed betting, unfinished events, changed idempotency payloads, and conflicting winners. Provider/database unavailability or lock timeouts return a controlled `503`, without leaking SQL or partially committing work. Unexpected failures return a sanitized `500`.

**Alternatives:** A completely custom JSON API ignores the user's direction. Running Strapi CMS conflicts with the approved Java backend and adds unneeded content lifecycle behavior. Generic update/delete routes would permit invalid financial or outcome mutations. RFC Problem Details would be reasonable independently but does not match the requested error envelope.

### 5. Persist financial invariants and immutable receipts

Use Flyway-managed tables with generated numeric primary keys and unique public UUID document IDs:

| Table | Important data and constraints |
| --- | --- |
| `users` | Balance in EUR; nonnegative check; fixed seeded document IDs |
| `events` | Provider identity mapping; normalized session metadata and UTC times; event row is the concurrency gate |
| `event_participants` | Event foreign key, external driver key, number and full name; unique event/source-driver mapping |
| `odds_quotes` | Event/participant binding, odds constrained to 2/3/4, issuance and expiry timestamps |
| `bets` | User, event, participant, quote, positive stake, immutable accepted odds, status and credited amount |
| `bet_requests` | Unique `(user_id, idempotency_key)`, canonical request fields, original HTTP status/envelope, and associated bet |
| `event_outcomes` | Unique event foreign key, winning participant, recording time, and immutable response summary |

Use composite foreign keys where needed to prevent pairing a quote or winner with a participant from a different event. Bet states are `PENDING`, `WON`, and `LOST`; pending credited amounts are null, lost amounts zero, and winning amounts equal the calculated **Payout**. Index event/status for processing bets and user/key for receipt lookup. An outcome row is authoritative for closed betting; there is no independently resettable lifecycle flag.

Represent money with Java `BigDecimal` and PostgreSQL `NUMERIC(19,2)`, never floating point. Accept positive decimal-string stakes with at most two fractional digits, normalize exactly to scale 2, and reject exponent notation, excess precision, and out-of-range amounts rather than rounding. Check multiplication, aggregate winnings, and resulting balances against storage bounds before writing; range conflicts roll back the operation. EUR is fixed, not a selectable currency. A winning **Payout** includes the original stake.

Seed documented users with €100 through a versioned migration, using insert-only semantics. Flyway applies the gift once; neither application startup nor mock import updates an existing balance. Keep quote, bet, and successful-request records across restart; do not introduce a short receipt TTL that would allow a repeated debit.

**Alternatives:** In-memory storage loses money and idempotency state on restart. Floating point risks rounding errors. Reusing the mutable bet as the retry response changes a successful response after **Settlement**; a stored immutable receipt avoids that ambiguity. An independent ledger is useful for production auditability but is not needed to satisfy this assignment.

### 6. Issue server-owned, independently expiring quotes

For each selection on the requested page, generate an independent uniform integer from 2 through 4 and persist an **Odds quote** before returning it. Record `expiresAt = issuedAt + 5 minutes`. Use UTC timestamps at microsecond precision consistently with PostgreSQL storage. Validity is strict: the lock-protected validation time must be earlier than `expiresAt`; equality is expired.

Refreshing a listing issues new quotes without invalidating earlier unexpired quotes. A quote is not consumed by a bet: different idempotency keys may place multiple funded bets at that quote until expiry or outcome recording. Never accept client-supplied odds or recalculate odds on placement. Store accepted odds on the bet so future listings cannot change its prize.

Listing may still display a settled event and its randomly priced selections, but marks betting closed; a quote never overrides that closure. Send `Cache-Control: no-store` so generated quotes are not served from an intermediary cache. Quote persistence is an incidental read-operation effect; it creates no monetary obligation and never changes balances.

**Alternatives:** Regenerating odds during placement violates the accepted price. A signed stateless quote is possible but requires signing/key rotation and still needs database-backed closure and receipts; persisted offers are simpler here. Invalidating every older quote on refresh creates surprising client races without a requirement to do so.

### 7. Serialize monetary changes with database row locks

Use PostgreSQL `READ COMMITTED` and explicit `SELECT ... FOR UPDATE`, with one application transaction per placement or **Settlement**. Every monetary operation locks exactly one event first, then any affected user rows in ascending database-ID order. Never acquire another event lock after a user lock. This works across application instances; Java `synchronized` is not a correctness mechanism.

**Placement flow:**

1. Validate request shape, normalize UUIDs and the EUR amount, and look up a successful receipt by user/key. Equal canonical fields return the saved `201` envelope; different fields return a conflict. Perform this check before checking current quote expiry or event state.
2. Lock the event, then the user. Recheck the receipt under the user lock, since a concurrent request on another event may have committed the same user/key. Matching retries still return the saved receipt before eligibility checks.
3. Validate that the user exists, the event has no recorded outcome, the participant and quote belong to the requested event/driver, the quote is still valid after any lock wait, funds are sufficient, and the potential prize fits the monetary storage range.
4. Insert the pending **Single bet** with copied accepted odds, subtract the stake, and insert the immutable request/response receipt. Commit all three changes together.

Canonical request equivalence includes user, event, driver, quote, and the normalized amount; `10`, `10.0`, and `10.00` as decimal strings are equivalent. Reject unknown body fields rather than silently excluding them from comparison. Failed attempts roll back and do not consume the key. Uniqueness constraints remain a final defense against duplicate writes.

**Outcome flow:**

1. Lock the event. If an outcome exists, return its stored summary for the same winner or reject a different winner; do not credit again.
2. For a first outcome, verify the supplied winner is a persisted event participant and the current time is at or after the scheduled end.
3. Read the event's pending bets. All placements require the same event lock, so the set cannot grow while processing. Lock winning users in ascending ID order, calculate each bet's result and aggregate credits per user, and validate monetary ranges.
4. Record the outcome, update all pending bets, and add winning credits in the same transaction. An event with no bets still records an outcome and closes betting.
5. Commit before returning the summary. Any failure rolls back the outcome, every status change, and every balance credit.

A placement that obtains the event lock first can commit and must be included in the following **Settlement**. If outcome processing commits first, a new placement is rejected; a successful earlier placement replay is still allowed. Different-event operations sharing users follow the same lock order, preventing lost updates and lock cycles. Timeouts surface as retryable failures; clients retry with the same placement key or winner.

**Alternatives:** Read-then-update without locks permits overspending and missed bets. Optimistic retries can work but complicate multi-user outcome processing. A queue/outbox would be justified for much larger events but would change the approved atomic synchronous behavior.

### 8. Verify behavior through HTTP and real PostgreSQL

Write the four capability specifications before implementation and use their fenced Gherkin as the acceptance source. Keep generated feature files disposable. The effective acceptance run must compose active deltas with main specs, exclude archives, boot/stop the service with one command, fail on pending/undefined steps, and produce an HTML report. Verify balances through test-only database inspection rather than adding business endpoints.

Use JUnit for domain and adapter tests, Testcontainers with the selected PostgreSQL version for migrations/transactions, and independent connections plus barriers for race tests. Cover simultaneous overspending, duplicate placement, cross-event shared-user updates, placement versus outcome recording, duplicate/conflicting outcomes, and rollback after an injected mid-operation failure. Use a fixed clock for quote-expiry and event-end boundary tests and deterministic odds injection for prize assertions; separately verify the real generator only returns 2, 3, or 4.

The repository's acceptance skill supports JavaScript or Python runners and currently records neither. The acceptance harness language remains an explicit open decision; do not silently select Cucumber-JVM or scaffold a runner without recording the supported stack. Application and JUnit tests remain Java regardless.

**Alternatives:** Mock-only repository tests cannot prove PostgreSQL locking behavior. Checking balances only through response bodies can miss incorrect persistence. A handwritten `.feature` source duplicates the required OpenSpec source of truth.

## Risks / Trade-offs

- [Java 27 has a shorter support window than an LTS release] -> Pin the verified patch and document upgrade ownership; do not silently downgrade the user's selected stack.
- [The local toolchain cannot build the selected runtime yet] -> Supply the pinned wrapper and containerized build, and verify images and dependency compatibility during implementation.
- [Partial Strapi compatibility could be mistaken for full CMS compatibility] -> Publish the precise supported routes, query grammar, envelopes, embedded-market behavior, and exclusions.
- [Event/user locking reduces throughput for hot events or accounts] -> Keep provider calls outside transactions, use explicit lock order and bounded waits, and accept serialization for the assignment dataset.
- [Synchronous outcome processing scales with all pending bets] -> Use set-oriented reads and per-user aggregated credits without splitting the atomic transaction; revisit asynchronous processing only as a separate requirement.
- [Repeated listings accumulate quotes] -> Quote only the requested page and index expiry; defer retention cleanup until it can preserve referenced offers and successful-retry guarantees.
- [Extreme repeated winnings can exceed fixed monetary storage bounds] -> Validate exact arithmetic and fail atomically with a range-conflict code rather than truncate, round, or partially settle.
- [Multiple instances can disagree about wall time] -> Use UTC, consistent stored precision, and synchronized clocks; test expiry after lock waits. A database-clock policy can replace the injected clock in a production extension.
- [Trusting user IDs and outcome submissions permits impersonation or false winners] -> Document the assignment-only trust model; require a separate security change before exposing the service publicly.
- [Provider corrections or duplicate events are not reconciled] -> Freeze imported snapshots in this change and preserve provider-scoped mappings; design a deliberate reconciliation policy before enabling changing live sources.

## Migration Plan

1. Complete capability specifications, proposed ADR records, and acceptance-first tasks. Keep specs-zone and code-zone changes in separate committed checkpoints.
2. During implementation, add the Java application, Maven Wrapper, container build, dependency pins, and Flyway migrations. Verify the pinned runtime and build dependencies without changing system-wide Java implicitly.
3. Start PostgreSQL on a named Docker volume, apply schema/seed migrations, import the mock catalog without resetting existing rows, and mark the service ready only after initialization succeeds.
4. Document sample requests, seeded user document IDs, filter values, the trusted-input model, and restart behavior. Verify both a fresh database and restart with existing users, quotes, receipts, and outcomes.
5. Run unit, integration, and effective acceptance suites, including financial race tests. Test infrastructure must use isolated databases/containers, never erase a developer's persistent volume.
6. Roll back application artifacts only when they remain schema-compatible. Prefer forward-fix migrations; do not automatically drop tables, erase volumes, reverse paid outcomes, or reseed balances. There is no existing application/data migration in this repository.

## Open Questions

- Which supported acceptance harness should be recorded in `openspec/config.yaml`: JavaScript/cucumber-js or Python/behave? Resolve this before runner scaffolding, not by changing the Java application stack.
- Exact build/runtime image tags and digests, and test-library versions within Spring Boot dependency management, require implementation-time resolution and a real smoke test. The selected Java and Spring Boot versions have documented compatibility, not yet an executed build.
- No in-force ADR requires supersession. The later ADR step should capture significant choices from this design as proposed records; the repository has no recorded ADR-style preference yet.
- No live provider contract is available. Pagination/authentication/rate limits and mutable upstream metadata policies must be resolved when a live adapter is introduced, not invented for the mock.

References checked on 2026-12-09:

- [Strapi REST endpoints and flattened request/response conventions](https://docs.strapi.io/cms/api/rest)
- [Strapi filter syntax and implicit AND](https://docs.strapi.io/cms/api/rest/filters)
- [Strapi page pagination and conversion rules](https://docs.strapi.io/cms/api/rest/sort-pagination)
- [Strapi REST error envelope](https://docs.strapi.io/cms/error-handling)
- [Adoptium available Java releases](https://api.adoptium.net/v3/info/available_releases)
- [Temurin 27 GA runtime metadata](https://api.adoptium.net/v3/assets/latest/27/hotspot?architecture=x64&image_type=jdk&os=linux&release_type=ga)
- [Spring Boot system requirements](https://docs.spring.io/spring-boot/system-requirements.html)
- [Maven release metadata](https://repo.maven.apache.org/maven2/org/apache/maven/apache-maven/maven-metadata.xml)
