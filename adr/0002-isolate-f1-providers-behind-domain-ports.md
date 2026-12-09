# ADR-0002: Isolate F1 providers behind application-owned ports

- Status: accepted
- Date: 2026-12-09
- Originating change: `build-f1-betting-backend`

## Context

More F1 event APIs will be added in the future, but the original provider link was not supplied and the user selected a mock implementation first. Upstream systems can differ in session shapes, driver identifiers, filtering, availability, and lifecycle semantics. Betting behavior and public resource identity must not depend on those details.

## Considered Options

- Application-owned catalog ports with provider-specific adapters and normalized snapshots.
- Direct use of an upstream client and its DTOs in controllers and betting services.
- A separate provider-integration service deployed independently.

## Decision

Define an application-owned F1 provider port that returns normalized sessions and participants. Put source requests, response mapping, and external identifiers inside replaceable adapters. Start with fixed local fixtures; generate betting odds independently of those fixtures.

Use application-owned public UUID document IDs. Persist provider-scoped source mappings, and treat driver selections as event participants rather than assuming a driver number is a universal identity. Preserve imported identities and the selections referenced by quotes and bets.

Obtain provider data before monetary transactions. Placement and outcome processing use persisted snapshots rather than calling an external provider while holding account or event locks. Keep the port, adapters, and betting use cases inside the same application.

## Consequences

- Good: A future adapter can change upstream integration without changing betting rules or exposing source-specific IDs in the public contract.
- Good: The initial service runs without external credentials or network availability, and provider mapping can be contract-tested separately.
- Good: Existing quotes and accepted bets remain meaningful across restart and catalog reimport.
- Bad: Normalization, source mappings, and snapshot persistence add code compared with directly returning provider DTOs.
- Bad: Insert-only snapshots do not reconcile upstream corrections; multiple sources may represent the same real-world event.
- Follow-up: Define metadata-refresh, deduplication, authentication, and rate-limit policies when a real adapter is introduced; do not imply those features exist in the mock-first implementation.
