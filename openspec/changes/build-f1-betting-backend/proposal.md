## Why

The repository has no backend for discovering Formula 1 betting opportunities, placing bets, or settling results. This change establishes a small, reliable betting service with replaceable event data providers and consistent handling of odds, stakes, and winnings.

## What Changes

- Expose exactly three REST business operations: list events, place a bet, and record an outcome using a supplied event ID and winning driver ID.
- Treat each provider session as an **F1 event**. Support optional session-type, year, and country filters, returning relevant event data and a **Driver market** with participating drivers' full names, ID numbers, and randomly generated integer win odds of 2, 3, or 4.
- Issue an identified **Odds quote** for each event/driver offer, valid for five minutes. Listing refreshes generate new quotes; placement uses an unexpired quote and retains its accepted odds for settlement.
- Introduce an **F1 provider** boundary that keeps betting behavior independent of upstream APIs and data formats. Start with fixed local event/driver fixtures, while generating odds randomly; live integrations are outside this change.
- Let a pre-registered user, identified by a supplied user ID, place a **Single bet** with a positive EUR stake and sufficient funds. Record the bet and debit the balance atomically. Historical events remain open for betting until the application records an outcome, after which new bets are rejected even with an unexpired quote.
- Require an `Idempotency-Key` for placement. Repeating the same successful request for the same user and key returns the original bet without another debit, even if its quote has since expired or its event has settled. Reusing the key with different request details returns a conflict; different keys permit multiple bets on the same event.
- Accept an outcome only after the event's scheduled end and only for a participating winning driver. **Settlement** records the outcome, marks pending bets won or lost, and credits winnings atomically, including under concurrent requests. Concurrent placement must not leave an accepted bet outside this processing or accept a new bet after outcome recording.
- Calculate a winning **Payout** as the stake multiplied by the stored accepted odds, including the original stake; a losing bet pays zero. A €10 bet at odds of 3 debits €10 on placement and credits €30 on a win.
- Make repeated submission of the same winner succeed without paying twice. Reject a different winner after **Settlement**; result corrections are outside scope.
- Seed documented, pre-registered user IDs once with €100 each. Reject unknown users and preserve balances across restarts without repeating the initial credit.
- Exclude registration, authentication, deposits, withdrawals, balance/history endpoints, and live provider integrations. User identity and outcome submission are trusted inputs for this assignment, not a production security model.

## Capabilities

### New Capabilities

- `f1-event-catalog`: Discover and filter each provider-neutral **F1 event**, expose its **Driver market**, and issue an expiring **Odds quote** for each offer, initially using a fixture-backed **F1 provider**.
- `single-bet-placement`: Accept a **Single bet** using a valid quote and sufficient funds, retain accepted odds, debit the balance, enforce outcome-based betting closure, and provide request idempotency.
- `event-settlement`: Validate submitted outcomes against event timing and participation, perform atomic **Settlement**, calculate each **Payout**, and prevent conflicting outcomes or duplicate credits.
- `user-balances`: Maintain persistent EUR balances, seed known users once, reject unknown users, and ensure concurrency-safe monetary updates for placement and **Settlement**. This internal capability adds no business endpoint.

### Modified Capabilities

None. There are no existing specifications.

## Impact

- Establish a backend using the latest generally available Java release (not an early-access build), Spring Boot, and Maven, with REST contracts for the three business operations. Pin the exact Java version and verify framework/tooling compatibility during design.
- Add PostgreSQL persistence and Flyway migrations for seeded users, balances, quotes, bets, and recorded outcomes, with transaction-safe monetary processing.
- Add the replaceable **F1 provider** boundary and local fixture data; no external API availability or credentials are required initially.
- Add Docker Compose support for running the service and database locally, plus documentation for setup, seeded user IDs, and operation contracts.
- Add executable acceptance coverage sourced from specifications, alongside JUnit unit tests and PostgreSQL integration tests using Testcontainers, covering the business rules and monetary/concurrency invariants.
- Introduce a project glossary and companion reference for the selected betting-domain terms.
