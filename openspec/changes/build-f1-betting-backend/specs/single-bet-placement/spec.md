# single-bet-placement

Scenarios use names as fixture aliases for public UUID document IDs. Balance and bet-state assertions are verified through isolated test inspection, not additional business endpoints. An open event has no recorded application outcome, regardless of its calendar date.

## ADDED Requirements

### Requirement: Record one funded bet at the accepted quoted price

The system SHALL expose `POST /api/bets` with a nonblank `Idempotency-Key` and a body wrapped in `data` containing `userId`, `eventId`, `driverId`, `quoteId`, and a positive EUR `amount` as a decimal string. ID fields SHALL reference public UUID document IDs. The selected quote SHALL belong to the same event and participant. Placement SHALL atomically record a `PENDING` bet, retain the accepted integer odds, debit the stake, and store its successful response. Historical events SHALL be eligible until an outcome is recorded.

The `201` response SHALL contain flattened `data` with numeric `id`, UUID `documentId`, the supplied references, normalized `amount`, accepted `odds`, `status: PENDING`, `payout: null`, and UTC `createdAt`, plus `meta: {}`. No response SHALL be successful before the monetary transaction commits.

Every placement error SHALL contain `data: null` and an `error` object with numeric `status` equal to the HTTP status, `name`, a nonempty safe `message`, and `details.code`, without an internal stack trace or SQL.

#### Scenario: Place a historical-event bet

```gherkin
Given Alice has "100.00" EUR
And the finished event "Monza Race 2024" has no recorded outcome
And Alice has an unexpired quote at odds 3 for Max Verstappen in that event
When Alice places a "10.00" EUR bet using that quote and key "bet-1"
Then a Strapi-style placement receipt is returned with status 201
And the bet is pending with amount "10.00", odds 3, and no payout
And Alice's balance is "90.00" EUR
```

#### Scenario: Accept a stake equal to the full balance

```gherkin
Given Alice has "100.00" EUR and a valid open-event quote
When Alice places a "100.00" EUR bet using that quote and key "all-funds"
Then a Strapi-style placement receipt is returned with status 201
And Alice's balance is "0.00" EUR
```

#### Scenario: Reuse an unexpired quote for separate bets

```gherkin
Given Alice has "100.00" EUR and a valid open-event quote
When Alice places two "10.00" EUR bets using that quote and different keys
Then two distinct pending bets are accepted
And Alice's balance is "80.00" EUR
```

#### Scenario: Accept an earlier quote after a listing refresh

```gherkin
Given Alice has "100.00" EUR and an unexpired odds-2 quote for Max Verstappen
And a listing refresh has issued a new odds-4 quote for the same open event and driver
When Alice places "10.00" EUR using the earlier quote and a fresh key
Then a Strapi-style placement receipt is returned with status 201
And the bet's accepted odds are 2 and Alice has "90.00" EUR
```

### Requirement: Validate placement inputs without monetary side effects

The system SHALL reject missing fields, missing or blank idempotency keys, unwrapped or unknown body fields, malformed UUIDs, numeric JSON amounts, nonpositive stakes, exponent notation, more than two fractional digits, and amounts outside `NUMERIC(19,2)` with `400`/`ValidationError` and code `INVALID_REQUEST`. Amount strings SHALL contain digits with an optional decimal point and one or two fractional digits, without signs or surrounding whitespace. It SHALL normalize valid amount strings to two decimal places without rounding.

Unknown users, events, event participants, and quotes SHALL return `404`/`NotFoundError` with the corresponding code below. A known quote bound to another selection SHALL return `400`/`ValidationError` with code `QUOTE_SELECTION_MISMATCH`. Rejection SHALL NOT create a bet, consume an idempotency key, or debit a balance.

#### Scenario Outline: Reject an invalid stake

```gherkin
Given Alice has "100.00" EUR and a valid open-event quote
When Alice submits amount string "<amount>" using that quote and a fresh key
Then a Strapi-style error is returned with status 400, name "ValidationError", and code "INVALID_REQUEST"
And Alice has "100.00" EUR with no new bet or successful receipt

Examples:
  | amount                |
  | 0                     |
  | -1.00                 |
  | 1.001                 |
  | 1e1                   |
  | NaN                   |
  | 100000000000000000.00 |
```

#### Scenario Outline: Reject a malformed placement contract

```gherkin
Given Alice has "100.00" EUR and an otherwise valid bet request
When the client submits that request with "<defect>"
Then a Strapi-style error is returned with status 400, name "ValidationError", and code "INVALID_REQUEST"
And Alice has "100.00" EUR with no new bet or successful receipt

Examples:
  | defect                     |
  | no data wrapper            |
  | a missing driverId         |
  | an unknown body field      |
  | a numeric JSON amount      |
  | a malformed event UUID     |
  | no Idempotency-Key header  |
  | a blank Idempotency-Key    |
```

#### Scenario Outline: Reject an unknown referenced resource

```gherkin
Given Alice has "100.00" EUR and an otherwise valid bet request
When the client replaces "<field>" with an unknown well-formed document ID
Then a Strapi-style error is returned with status 404, name "NotFoundError", and code "<code>"
And no new bet or successful receipt is recorded
And every user's balance is unchanged

Examples:
  | field   | code            |
  | userId  | USER_NOT_FOUND  |
  | eventId | EVENT_NOT_FOUND |
  | driverId | DRIVER_NOT_FOUND |
  | quoteId | QUOTE_NOT_FOUND |
```

#### Scenario Outline: Reject a quote bound to another selection

```gherkin
Given Alice has "100.00" EUR and a valid quote for Max Verstappen in "Monza Race 2024"
When Alice attempts to use that quote for "<selection>"
Then a Strapi-style error is returned with status 400, name "ValidationError", and code "QUOTE_SELECTION_MISMATCH"
And Alice has "100.00" EUR with no new bet or successful receipt

Examples:
  | selection                           |
  | Lando Norris in Monza Race 2024     |
  | Max Verstappen in Spa Race 2023     |
```

### Requirement: Enforce quote expiry, event closure, and sufficient funds

A new placement SHALL require the validation time to be strictly earlier than quote expiry, no recorded event outcome, sufficient balance, and a representable potential payout. Quote validity SHALL be checked after any wait for competing monetary work. Failure SHALL return `409`/`ConflictError` with `QUOTE_EXPIRED`, `EVENT_SETTLED`, `INSUFFICIENT_FUNDS`, or `MONEY_LIMIT_EXCEEDED` respectively, without recording or debiting the bet. Existing successful-request replays SHALL take precedence over these new-placement checks.

#### Scenario: Accept a quote immediately before its expiry

```gherkin
Given Alice has "100.00" EUR and a quote expiring at "2026-12-09T12:05:00.000000Z"
When Alice's new "10.00" EUR bet is validated at "2026-12-09T12:04:59.999999Z"
Then a Strapi-style placement receipt is returned with status 201
And Alice's balance is "90.00" EUR
```

#### Scenario Outline: Reject quotes at and after the expiry boundary

```gherkin
Given Alice has "100.00" EUR and a quote expiring at "2026-12-09T12:05:00.000000Z"
When Alice's new "10.00" EUR bet is validated at "<time>"
Then a Strapi-style error is returned with status 409, name "ConflictError", and code "QUOTE_EXPIRED"
And Alice has "100.00" EUR with no new bet or successful receipt

Examples:
  | time                       |
  | 2026-12-09T12:05:00.000000Z |
  | 2026-12-09T12:05:00.000001Z |
```

#### Scenario: Reject a quote that expires while placement waits

```gherkin
Given Alice's quote expires at "2026-12-09T12:05:00.000000Z"
And her new bet is waiting for competing event work before that time
When the bet reaches eligibility validation at "2026-12-09T12:05:00.000000Z"
Then a Strapi-style error is returned with status 409, name "ConflictError", and code "QUOTE_EXPIRED"
And no stake is debited and no bet is recorded
```

#### Scenario: Reject a fresh bet after outcome recording despite a valid quote

```gherkin
Given Alice has "100.00" EUR and an unexpired quote for "Monza Race 2024"
And that event has a recorded outcome
When Alice places a new "10.00" EUR bet using that quote and a fresh key
Then a Strapi-style error is returned with status 409, name "ConflictError", and code "EVENT_SETTLED"
And Alice has "100.00" EUR with no new bet or successful receipt
```

#### Scenario: Reject a stake exceeding the available balance

```gherkin
Given Alice has "9.99" EUR and a valid open-event quote
When Alice places a "10.00" EUR bet using that quote and a fresh key
Then a Strapi-style error is returned with status 409, name "ConflictError", and code "INSUFFICIENT_FUNDS"
And Alice has "9.99" EUR with no new bet or successful receipt
```

#### Scenario: Reject a possible prize outside the monetary range

```gherkin
Given Alice has "99999999999999999.99" EUR and a valid quote at odds 4
When Alice places a "30000000000000000.00" EUR bet using that quote and a fresh key
Then a Strapi-style error is returned with status 409, name "ConflictError", and code "MONEY_LIMIT_EXCEEDED"
And Alice has "99999999999999999.99" EUR with no new bet or successful receipt
```

### Requirement: Make successful placement retries stable and user-scoped

The system SHALL identify a successful request by `(userId, Idempotency-Key)` and compare canonical user, event, driver, quote, and amount values. Equivalent requests SHALL return the original `201` envelope without another bet or debit, including after quote expiry, event closure, or restart. Equivalent amount spellings SHALL compare equal. Changed canonical fields SHALL return `409`/`ConflictError` with code `IDEMPOTENCY_CONFLICT`, before revalidating their eligibility. The same key for another user SHALL be independent.

#### Scenario Outline: Treat equivalent amount spellings as one request

```gherkin
Given Alice successfully placed "10.00" EUR with key "bet-1" and has "90.00" EUR
When Alice repeats the same selection and key with amount string "<amount>"
Then the original placement response is returned unchanged with status 201
And Alice still has "90.00" EUR and only one bet

Examples:
  | amount |
  | 10     |
  | 10.0   |
  | 10.00  |
```

#### Scenario Outline: Replay a successful request after later lifecycle changes

```gherkin
Given Alice has a successful placement receipt for key "bet-1"
And "<change>" has happened since that placement
When Alice repeats the original request with key "bet-1"
Then the original placement response is returned unchanged with status 201
And there is no additional bet or balance change

Examples:
  | change                     |
  | its quote expired          |
  | its event was settled      |
  | the service was restarted  |
```

#### Scenario Outline: Reject a changed request under a successful key

```gherkin
Given Alice has a successful placement receipt for key "bet-1"
When Alice repeats that key with a different "<field>"
Then a Strapi-style error is returned with status 409, name "ConflictError", and code "IDEMPOTENCY_CONFLICT"
And there is no additional bet or balance change

Examples:
  | field   |
  | amount  |
  | eventId |
  | driverId |
  | quoteId |
```

#### Scenario: Permit another user to use the same key

```gherkin
Given Alice and Bob each have "100.00" EUR and the same valid event quote
When each places "10.00" EUR using key "bet-1"
Then two distinct pending bets are accepted
And Alice and Bob each have "90.00" EUR
```

#### Scenario: Collapse concurrent duplicate submissions

```gherkin
Given Alice has "100.00" EUR and a valid open-event quote
When two identical "10.00" EUR requests with key "bet-1" are submitted concurrently
Then both return the same original placement response with status 201
And Alice has "90.00" EUR and only one bet
```

#### Scenario: Resolve concurrent key reuse across different events

```gherkin
Given Alice has "100.00" EUR and valid quotes for two open events
When two "10.00" EUR bets on those different events use the same key concurrently
Then exactly one request returns a placement receipt with status 201
And the other returns status 409 with code "IDEMPOTENCY_CONFLICT"
And Alice has "90.00" EUR and only one bet
```

### Requirement: Roll back failed placement and preserve safe retry

If placement fails before commit, the system SHALL leave no partial bet, debit, or successful-request receipt. Unexpected failures SHALL return sanitized `500` errors with code `INTERNAL_ERROR`; dependency unavailability or lock timeout SHALL return `503` with code `SERVICE_UNAVAILABLE`. A failed attempt SHALL leave its key available for a later successful request.

#### Scenario: Roll back a failure after the debit is attempted

```gherkin
Given Alice has "100.00" EUR and a valid open-event quote
And a test-only fault will interrupt placement after its debit is attempted
When Alice places a "10.00" EUR bet using that quote and key "retryable-bet"
Then a Strapi-style error is returned with status 500, name "ApplicationError", and code "INTERNAL_ERROR"
And Alice has "100.00" EUR with no new bet or successful receipt
```

#### Scenario: Reuse a key after a rolled-back attempt

```gherkin
Given Alice's "10.00" EUR request with key "retryable-bet" previously rolled back completely
And she has "100.00" EUR and the original quote is still valid
When Alice repeats that request without the fault
Then a Strapi-style placement receipt is returned with status 201
And Alice has "90.00" EUR and only one bet
```

#### Scenario: Fail without a debit when event access times out

```gherkin
Given Alice has "100.00" EUR and a valid open-event quote
And competing work holds that event beyond the configured access timeout
When Alice places "10.00" EUR using that quote and a fresh key
Then a Strapi-style error is returned with status 503, name "ServiceUnavailableError", and code "SERVICE_UNAVAILABLE"
And Alice has "100.00" EUR with no new bet or successful receipt
```
