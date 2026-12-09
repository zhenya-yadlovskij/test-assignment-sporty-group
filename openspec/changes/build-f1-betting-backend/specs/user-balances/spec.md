# user-balances

Balances are an internal financial capability, not a fourth business operation. Alice and Bob denote documented pre-registered user fixtures. The acceptance harness inspects account state in its isolated test database; it SHALL NOT require a balance, deposit, withdrawal, registration, or history endpoint.

## ADDED Requirements

### Requirement: Give each seeded user exactly one initial EUR gift

The system SHALL provide documented, pre-registered user document IDs and initialize each to `"100.00"` EUR once. Repeating startup or applying already-applied migrations SHALL NOT reset balances, recreate accounts, or repeat the gift. Supplied unknown IDs SHALL NOT implicitly register a user.

#### Scenario: Initialize documented users on a new database

```gherkin
Given a fresh application database
When the service completes its initial startup
Then each documented pre-registered user has "100.00" EUR
And each has one stable public user document ID
```

#### Scenario: Preserve a debited balance across restart

```gherkin
Given Alice started with "100.00" EUR and placed a valid "10.00" EUR bet
When the service restarts against the same database
Then Alice still has "90.00" EUR under the same user document ID
And her bet and successful placement receipt still exist unchanged
```

#### Scenario: Preserve winnings without repeating the initial gift

```gherkin
Given Alice started with "100.00" EUR and won a "10.00" EUR bet at odds 3
When the service restarts and catalog initialization runs again
Then Alice still has "120.00" EUR under the same user document ID
And the bet's payout remains "30.00" with its outcome preserved
```

#### Scenario: Do not create a user from a placement request

```gherkin
Given a valid open-event quote and an unknown well-formed user document ID
When that unknown user attempts a "10.00" EUR bet
Then a Strapi-style error is returned with status 404, name "NotFoundError", and code "USER_NOT_FOUND"
And no user is created or credited
And every existing user's balance is unchanged
```

### Requirement: Apply monetary changes exactly without overdrafts

Balances, stakes, and payouts SHALL use exact EUR amounts at two-decimal precision. Successful placement SHALL subtract the stake once; winning settlement SHALL add the stored-odds payout once; losing settlement SHALL add zero. Balances SHALL never become negative. Invalid or failed operations SHALL leave them unchanged.

#### Scenario: Subtract repeated fractional-EUR stakes exactly

```gherkin
Given Alice has "100.00" EUR and a valid open-event quote
When she places three "0.10" EUR bets with distinct keys
Then all three bets are accepted
And Alice has exactly "99.70" EUR
```

#### Scenario: A losing bet does not debit the stake again

```gherkin
Given Alice started with "100.00" EUR and placed a "10.00" EUR bet
When another participating driver wins that finished event
Then Alice's bet is lost with payout "0.00"
And Alice still has "90.00" EUR
```

### Requirement: Protect a user's funds across concurrent operations

The system SHALL serialize debits and credits affecting the same user even when they involve different events. It SHALL prevent overspending, lost credits, and deadlocks caused by inconsistent acquisition order. Concurrent successful outcomes SHALL retain all corresponding credits, not overwrite another operation's balance update.

#### Scenario Outline: Prevent two requests from spending the same funds

```gherkin
Given Alice has "100.00" EUR and valid quotes for "<eventScope>"
When she submits two "60.00" EUR bets with different keys concurrently
Then exactly one bet is accepted with status 201
And the other returns status 409 with code "INSUFFICIENT_FUNDS"
And Alice has "40.00" EUR and only one new bet

Examples:
  | eventScope          |
  | the same open event |
  | two different events|
```

#### Scenario: Preserve credits from concurrent events sharing multiple users

```gherkin
Given Alice and Bob initially have "100.00" EUR each
And each placed a winning "10.00" EUR bet at odds 3 on one finished open event
And each placed a winning "20.00" EUR bet at odds 2 on another finished open event
When the winning outcomes for both events are recorded concurrently
Then both outcomes succeed with status 201
And Alice and Bob each have "140.00" EUR
And all four bets are won with exactly one payout each
```

#### Scenario: Preserve a debit competing with a credit from another event

```gherkin
Given Alice started with "100.00" EUR and placed a winning "10.00" EUR bet at odds 3 on a finished open event
And Alice has a valid quote for a different open event
When its "30.00" EUR winning payout and a new "70.00" EUR bet on the other event are processed concurrently
Then both operations succeed
And Alice's balance is "50.00" EUR
And the original bet is won and the new bet is pending
```

### Requirement: Keep the public business API limited to the requested operations

The published business contract SHALL expose only event listing, placement, and outcome submission. It SHALL NOT expose registration, deposits, withdrawals, balance/history reads, or generic bet/outcome modifications. Static API documentation SHALL NOT count as another business operation.

#### Scenario: Publish only the three required business operations

```gherkin
Given the application API contract is available
When the client inspects its business operations
Then it contains exactly:
  | method | route               |
  | GET    | /api/events         |
  | POST   | /api/bets           |
  | POST   | /api/event-outcomes |
And it contains no registration, deposit, withdrawal, balance, history, or result-correction operation
```
