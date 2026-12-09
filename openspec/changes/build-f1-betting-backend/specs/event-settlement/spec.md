# event-settlement

An outcome is supplied by the caller, not randomly generated or fetched from historical race results. Named events and drivers are fixture aliases for public UUID document IDs. Pending-bet setup includes the original stake debit; balances are inspected by the test harness without adding read endpoints.

## ADDED Requirements

### Requirement: Record only finished-event outcomes with a participating winner

The system SHALL expose `POST /api/event-outcomes` accepting `{"data": {"eventId": "...", "winnerDriverId": "..."}}` with public UUID references. A first outcome SHALL require the current time to be at or after the event's scheduled end and the winner to be a participant in that event. It SHALL return `201` with flattened `data` containing numeric `id`, UUID `documentId`, `eventId`, `winnerDriverId`, UTC `recordedAt`, `wonBetCount`, `lostBetCount`, and decimal-string `totalPayout`, plus `meta: {}`.

Malformed bodies or IDs SHALL return `400`/`ValidationError` with code `INVALID_REQUEST`. An unknown event SHALL return `404`/`NotFoundError` with code `EVENT_NOT_FOUND`; a winner not in that event's market SHALL return `404`/`NotFoundError` with code `DRIVER_NOT_FOUND`. An unfinished event SHALL return `409`/`ConflictError` with code `EVENT_NOT_FINISHED`. Rejection SHALL leave outcomes, bet statuses, and balances unchanged.

Every outcome error SHALL contain `data: null` and an `error` object with numeric `status` equal to the HTTP status, `name`, a nonempty safe `message`, and `details.code`, without an internal stack trace or SQL.

#### Scenario: Record an outcome for a finished event with no bets

```gherkin
Given "Monza Race 2024" has finished, has no recorded outcome, and has no bets
And Max Verstappen participates in that event
When the client records Max Verstappen as that event's winner
Then a Strapi-style outcome document is returned with status 201
And it reports 0 won bets, 0 lost bets, and total payout "0.00"
And new betting on the event is closed
```

#### Scenario: Accept an outcome exactly at the scheduled end

```gherkin
Given an open event ends at "2026-12-09T15:00:00.000000Z" and includes Max Verstappen
And the current time is "2026-12-09T15:00:00.000000Z"
When the client records Max Verstappen as that event's winner
Then a Strapi-style outcome document is returned with status 201
```

#### Scenario: Reject an event before its scheduled end

```gherkin
Given an open event ends at "2026-12-09T15:00:00.000000Z" and includes Max Verstappen
And the current time is "2026-12-09T14:59:59.999999Z"
When the client records Max Verstappen as that event's winner
Then a Strapi-style error is returned with status 409, name "ConflictError", and code "EVENT_NOT_FINISHED"
And no outcome, bet status, or user balance has changed
```

#### Scenario Outline: Reject an invalid outcome request

```gherkin
Given a finished open event and an otherwise valid outcome request
When the client submits that request with "<defect>"
Then a Strapi-style error is returned with status <status>, name "<name>", and code "<code>"
And no outcome, bet status, or user balance has changed

Examples:
  | defect                         | status | name            | code             |
  | no data wrapper                | 400    | ValidationError | INVALID_REQUEST  |
  | a missing winnerDriverId       | 400    | ValidationError | INVALID_REQUEST  |
  | an unknown body field          | 400    | ValidationError | INVALID_REQUEST  |
  | a malformed event UUID         | 400    | ValidationError | INVALID_REQUEST  |
  | an unknown event document ID   | 404    | NotFoundError   | EVENT_NOT_FOUND  |
  | an unknown driver document ID  | 404    | NotFoundError   | DRIVER_NOT_FOUND |
  | a driver from another event    | 404    | NotFoundError   | DRIVER_NOT_FOUND |
```

### Requirement: Resolve all pending bets using their stored odds

Settlement SHALL atomically save the outcome, mark every pending bet on that event `WON` or `LOST`, and credit each winning stake multiplied by that bet's stored accepted odds. Winning payouts SHALL include the original stake; losing payouts SHALL be `"0.00"`. No additional stake refund or debit SHALL occur. Multiple bets per user SHALL each be resolved. Other events' bets SHALL remain unchanged.

#### Scenario: Settle multiple winning and losing selections

```gherkin
Given Alice and Bob initially have "100.00" EUR each
And these pending bets have been placed on the finished open event "Monza Race 2024":
  | user  | driver         | amount | odds |
  | Alice | Max Verstappen | 10.00  | 3    |
  | Alice | Lando Norris   | 5.00   | 4    |
  | Bob   | Lando Norris   | 20.00  | 2    |
When the client records Max Verstappen as that event's winner
Then Alice's Max Verstappen bet is won with payout "30.00"
And the two Lando Norris bets are lost with payout "0.00" each
And Alice has "115.00" EUR and Bob has "80.00" EUR
And the outcome reports 1 won bet, 2 lost bets, and total payout "30.00"
```

#### Scenario Outline: Include the stake in a winning payout

```gherkin
Given Alice initially has "100.00" EUR
And she has placed a "<stake>" EUR winning-selection bet at odds <odds> on a finished open event
When the client records that selection as the event winner
Then the bet is won with payout "<payout>"
And Alice's balance is "<balance>" EUR

Examples:
  | stake | odds | payout | balance |
  | 10.00 | 2    | 20.00  | 110.00  |
  | 10.00 | 3    | 30.00  | 120.00  |
  | 10.00 | 4    | 40.00  | 130.00  |
  | 0.01  | 3    | 0.03   | 100.02  |
```

#### Scenario: Ignore newly displayed odds when settling an accepted bet

```gherkin
Given Alice has placed "10.00" EUR on Max Verstappen at accepted odds 2
And a refreshed listing now offers odds 4 for that same event and driver
When the client records Max Verstappen as the finished event's winner
Then Alice's bet is won with payout "20.00"
And its accepted odds remain 2
```

#### Scenario: Leave other events untouched

```gherkin
Given Alice has a pending bet on "Monza Race 2024"
And Bob has a pending bet on the different event "Spa Race 2023"
When the client records the winner of the finished event "Monza Race 2024"
Then Bob's bet remains pending with no payout
And Bob's balance is unchanged
And "Spa Race 2023" remains open for betting
```

### Requirement: Make recorded outcomes immutable and safe to replay

The system SHALL return `200` and the original outcome document when the same winner is submitted again, without resolving bets or crediting balances again. This SHALL remain true after restart. A different winner for an event with a recorded outcome SHALL return `409`/`ConflictError` with code `OUTCOME_CONFLICT` and leave all existing financial results unchanged. No correction route SHALL exist.

#### Scenario Outline: Replay a recorded winner without a second payout

```gherkin
Given Alice's "10.00" EUR bet at odds 3 was won and she has "120.00" EUR
And the service "<restartState>"
When the client submits the same recorded winner again
Then the original outcome document is returned unchanged with status 200
And Alice still has "120.00" EUR and the bet still has payout "30.00"

Examples:
  | restartState         |
  | has not restarted    |
  | has restarted        |
```

#### Scenario: Reject a different winner after settlement

```gherkin
Given Max Verstappen is the recorded winner of "Monza Race 2024"
And all of that event's bets have been resolved
When the client submits Lando Norris as the winner of that event
Then a Strapi-style error is returned with status 409, name "ConflictError", and code "OUTCOME_CONFLICT"
And the recorded outcome, bet statuses, and user balances are unchanged
```

#### Scenario: Collapse concurrent submissions of the same winner

```gherkin
Given Alice initially had "100.00" EUR and placed a winning "10.00" EUR bet at odds 3
And its finished event has no outcome
When two requests submit the same winner concurrently
Then one request returns status 201 and the other returns status 200 with the same outcome document
And Alice has "120.00" EUR and the bet has been paid exactly once
```

#### Scenario: Accept only one of two concurrent conflicting winners

```gherkin
Given Alice and Bob initially have "100.00" EUR each
And Alice placed "10.00" EUR on Max Verstappen at odds 3 in a finished open event
And Bob placed "10.00" EUR on Lando Norris at odds 3 in that event
When those two drivers are submitted as conflicting winners concurrently
Then exactly one request returns status 201 and the other returns status 409 with code "OUTCOME_CONFLICT"
And all bets agree with the one recorded winner
And the combined balance of Alice and Bob is "210.00" EUR
```

### Requirement: Order placement and settlement without missing accepted bets

The system SHALL serialize event closure with placement so that every accepted new bet is either included in settlement or rejected after closure. It SHALL NOT leave an accepted bet pending on an event whose outcome was committed. Replaying a previously accepted placement SHALL remain permitted without adding a bet.

#### Scenario: Include a placement that commits before the competing outcome

```gherkin
Given Alice has "100.00" EUR and a valid odds-3 quote for Max Verstappen in a finished open event
When her "10.00" EUR bet and that winning outcome compete and placement is accepted first
Then placement and outcome each return status 201
And her bet is won with payout "30.00"
And Alice has "120.00" EUR with no pending bet on that event
```

#### Scenario: Reject a new placement when the competing outcome commits first

```gherkin
Given Alice has "100.00" EUR and a valid quote for a finished open event
When a new "10.00" EUR bet and that event's outcome compete and the outcome is recorded first
Then outcome recording returns status 201
And placement returns status 409 with code "EVENT_SETTLED"
And Alice has "100.00" EUR with no new bet
```

### Requirement: Roll back all outcome effects on failure

Any failed settlement SHALL leave no recorded outcome, no changed bet statuses, and no credits from that attempt. Unexpected failures SHALL return a sanitized `500`/`ApplicationError` with code `INTERNAL_ERROR`; dependency failure or lock timeout SHALL return `503`/`ServiceUnavailableError` with code `SERVICE_UNAVAILABLE`. Exact monetary range failure SHALL return `409`/`ConflictError` with code `MONEY_LIMIT_EXCEEDED`, not a rounded or partial payout. A retry after rollback SHALL be able to settle the event once.

#### Scenario: Roll back a failure after a winning credit is attempted

```gherkin
Given a finished open event has pending winning bets for Alice and Bob
And a test-only fault will interrupt settlement after the first credit is attempted
When the client records the winning driver
Then a Strapi-style error is returned with status 500, name "ApplicationError", and code "INTERNAL_ERROR"
And the event still has no outcome, all its bets are pending, and both balances are unchanged
```

#### Scenario: Retry a fully rolled-back settlement

```gherkin
Given Alice initially had "100.00" EUR and placed a winning "10.00" EUR bet at odds 3
And an earlier outcome request for that finished event rolled back completely
When the client repeats the same winner without the fault
Then a Strapi-style outcome document is returned with status 201
And Alice has "120.00" EUR and the bet has been paid exactly once
```

#### Scenario: Refuse a balance overflow without partial settlement

```gherkin
Given Alice has "99999999999999995.00" EUR and a pending winning bet with payout "10.00"
And that bet's finished event has no outcome
When the client records its winning driver
Then a Strapi-style error is returned with status 409, name "ConflictError", and code "MONEY_LIMIT_EXCEEDED"
And the event still has no outcome, its bets are pending, and all balances are unchanged
```

#### Scenario: Leave an event unchanged when access times out

```gherkin
Given a finished open event has pending bets
And competing work holds that event beyond the configured access timeout
When the client records a participating winning driver
Then a Strapi-style error is returned with status 503, name "ServiceUnavailableError", and code "SERVICE_UNAVAILABLE"
And the event still has no outcome, its bets are pending, and all balances are unchanged
```
