# Council Notes: proposal

## Author Summary

The completed author draft proposed three REST business operations and four behavior capabilities: event catalog, single-bet placement, event settlement, and internal user balances. It captured mock-first provider independence, expiring quotes, idempotency, and the approved Java/PostgreSQL stack.

## Reviewer Challenges

- “Submit or simulate” could imply generating a winner rather than accepting the supplied event and winning-driver IDs.
- Fixed mock fixtures could be confused with fixed odds.
- Placement should mention positive stakes and sufficient funds without prescribing detailed monetary handling.
- Successful retries must remain valid after quote expiry or event settlement.
- Placement racing settlement must not cause missed bets or post-outcome acceptance.

## Resolutions

- Accepted: Describe the outcome operation explicitly as recording a supplied event ID and winning driver ID; this preserves the assignment's simulation use case without generating results.
- Accepted: Distinguish fixed event/driver fixtures from randomly generated odds.
- Accepted: Use “supplied user ID” and defer its HTTP location to the API contract.
- Accepted: Include positive stakes, sufficient funds, stable successful retries, and placement/settlement concurrency invariants.
- Accepted: Shorten testing detail to proposal-level scope.
- Deferred: Exact quote-expiry boundary, behavior of earlier unexpired quotes after listing refresh, monetary precision/validation, and idempotency payload equivalence belong in specifications/design.
- User-directed amendment after the review: Replace Java 21 with the latest generally available Java release, excluding early-access builds; pin the exact version and verify compatibility during design.

## Remaining Risks

- No live provider contract has been supplied or validated; mock-first delivery must not imply compatibility with a particular upstream API.
- Specifications must bind each quote to its event and driver and precisely define expiry and replay behavior.
- Authentication and outcome corrections are excluded; this is an assignment service, not a production betting security model.
