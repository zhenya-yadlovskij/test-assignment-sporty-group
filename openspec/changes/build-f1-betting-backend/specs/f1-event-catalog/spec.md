# f1-event-catalog

The event catalog follows the supported Strapi 5 REST subset in `design.md`, not general Strapi CMS CRUD. Scenario names are fixture aliases; public references are the corresponding UUID `documentId` values.

## ADDED Requirements

### Requirement: List events with their complete driver markets

The system SHALL expose `GET /api/events` and return `200` with flattened event documents in `data` and page information in `meta.pagination`. Each event SHALL include numeric `id`, UUID `documentId`, `name`, `sessionType`, season `year`, `country`, UTC `startsAt` and `endsAt`, `bettingStatus`, and `driverMarket`. Each market selection SHALL include numeric `id`, UUID `documentId`, `fullName`, `driverNumber`, and a `quote` containing its UUID `documentId`, integer `odds`, `issuedAt`, and `expiresAt`. The market SHALL be included without `populate`; attributes SHALL NOT be nested under `data.attributes`.

#### Scenario: List an event with participating drivers

```gherkin
Given the open event "Monza Race 2024" has these participants:
  | fullName       | driverNumber |
  | Max Verstappen | 1            |
  | Lando Norris   | 4            |
When the client lists events
Then the response status is 200
And "Monza Race 2024" is returned as a flattened event document with its complete driver market
And each selection has a persisted quote with odds of 2, 3, or 4
And the response has the header "Cache-Control" with value "no-store"
```

#### Scenario: Show that a listed event is closed after its outcome is recorded

```gherkin
Given "Monza Race 2024" has a recorded outcome
When the client lists events
Then "Monza Race 2024" has betting status "CLOSED"
And its driver market still contains random odds of 2, 3, or 4
And listing has not changed any user's balance
```

### Requirement: Combine only the supported exact-match filters

The system SHALL support optional `filters[sessionType][$eq]`, `filters[year][$eq]`, and `filters[country][$eq]` with implicit AND. String comparisons SHALL be exact and case-sensitive against returned canonical values; year SHALL be an integer season year. Omitted filters SHALL impose no restriction. Unknown well-formed values SHALL produce an empty result, not a validation error. Every matching event SHALL remain reachable through pagination.

#### Scenario Outline: Filter the catalog by one field

```gherkin
Given the catalog contains exactly these events:
  | event                  | sessionType | year | country |
  | Monza Race 2024         | RACE        | 2024 | Italy   |
  | Monza Practice 2024     | PRACTICE    | 2024 | Italy   |
  | Monaco Qualifying 2023 | QUALIFYING  | 2023 | Monaco  |
  | Spa Race 2023           | RACE        | 2023 | Belgium |
When the client lists events with the exact filter "<field>" equal to "<value>"
Then the response status is 200
And the matching event count is <count>
And every returned event matches that exact filter

Examples:
  | field       | value | count |
  | sessionType | RACE  | 2     |
  | year        | 2024  | 2     |
  | country     | Italy | 2     |
  | country     | italy | 0     |
  | year        | 2022  | 0     |
```

#### Scenario: Apply all three filters together

```gherkin
Given the catalog contains exactly these events:
  | event                  | sessionType | year | country |
  | Monza Race 2024         | RACE        | 2024 | Italy   |
  | Monza Practice 2024     | PRACTICE    | 2024 | Italy   |
  | Monaco Qualifying 2023 | QUALIFYING  | 2023 | Monaco  |
  | Spa Race 2023           | RACE        | 2023 | Belgium |
When the client lists events with session type "RACE", year "2024", and country "Italy"
Then only "Monza Race 2024" is returned
And the matching event count is 1
```

#### Scenario: Omit all filters

```gherkin
Given the catalog contains 4 events
When the client lists events without filters
Then the response status is 200
And all 4 events are returned
```

### Requirement: Paginate with stable ordering and Strapi-style metadata

The system SHALL order events by `startsAt` ascending and then `documentId` ascending. It SHALL support only `pagination[page]` and `pagination[pageSize]`, defaulting to 1 and 25, with page size capped at 100. Empty values SHALL use defaults; integer values below 1 SHALL clamp to 1. Metadata SHALL contain `page`, effective `pageSize`, `pageCount`, and filtered `total`. No matches SHALL yield `pageCount: 0`; an out-of-range page SHALL return empty `data` without changing the total.

#### Scenario: Use default pagination

```gherkin
Given the catalog contains 105 events
When the client lists events without pagination parameters
Then 25 event documents are returned
And pagination metadata is:
  | page | pageSize | pageCount | total |
  | 1    | 25       | 5         | 105   |
```

#### Scenario Outline: Normalize page parameters

```gherkin
Given the catalog contains 105 events
When the client lists events with page "<page>" and page size "<pageSize>"
Then pagination reports effective page <effectivePage> and page size <effectiveSize>

Examples:
  | page | pageSize | effectivePage | effectiveSize |
  |      |          | 1             | 25            |
  | 0    | -2       | 1             | 1             |
  | 1    | 500      | 1             | 100           |
```

#### Scenario: Use public document identity as the ordering tie-breaker

```gherkin
Given 3 events have identical start times and distinct public document IDs
When the client reads all pages with page size 1
Then all 3 events are returned exactly once in ascending document ID order
```

#### Scenario: Request a page beyond the result set

```gherkin
Given the catalog contains 4 events
When the client lists events with page "3" and page size "2"
Then the response contains an empty data array
And pagination metadata is:
  | page | pageSize | pageCount | total |
  | 3    | 2        | 2         | 4     |
```

#### Scenario: Return zero-page metadata for no matches

```gherkin
Given the catalog has no events for year 2022
When the client lists events with the exact filter "year" equal to "2022"
Then the response contains an empty data array
And pagination metadata is:
  | page | pageSize | pageCount | total |
  | 1    | 25       | 0         | 0     |
```

### Requirement: Reject unsupported or malformed query expressions

The system SHALL return `400` with Strapi-style `ValidationError` and `details.code` equal to `INVALID_REQUEST` for unknown parameters, duplicate parameters, unsupported fields/operators, malformed year values, or non-integer pagination values. It SHALL NOT silently execute arbitrary query expressions, population, sorting, or offset pagination.

Every listing error SHALL use `{"data": null, "error": {"status": ..., "name": "...", "message": "...", "details": {"code": "..."}}}`, with numeric status equal to the HTTP status, a nonempty safe message, and no internal stack trace or SQL.

#### Scenario Outline: Reject invalid query parameters

```gherkin
Given the event catalog is available
When the client lists events with query "<query>"
Then a Strapi-style error is returned with status 400, name "ValidationError", and code "INVALID_REQUEST"

Examples:
  | query                                                  |
  | filters[year][$eq]=2024.5                               |
  | filters[year][$eq]=                                    |
  | filters[year][$gt]=2020                                 |
  | filters[driver][$eq]=Max                                |
  | filters[year][$eq]=2024&filters[year][$eq]=2023           |
  | pagination[page]=abc                                   |
  | pagination[pageSize]=2.5                               |
  | pagination[start]=0                                    |
  | populate=*                                            |
  | sort=year:desc                                         |
```

### Requirement: Generate independently expiring server-owned quotes

The system SHALL persist an independently generated uniform random integer from 2 through 4 for each returned event/driver offer. Each offer SHALL have a new quote document ID and UTC microsecond-precision timestamps separated by exactly five minutes. A refreshed list SHALL issue new quotes without invalidating earlier unexpired quotes. Quoting SHALL NOT debit balances, consume offers, or determine an event winner. Repeated random draws SHALL be allowed to have the same odds.

#### Scenario: Issue a five-minute quote

```gherkin
Given "Monza Race 2024" is open for betting
And the current time is "2026-12-09T12:00:00.000000Z"
When the client lists events
Then each returned quote was issued at "2026-12-09T12:00:00.000000Z"
And each returned quote expires at "2026-12-09T12:05:00.000000Z"
And every user's balance is unchanged
```

#### Scenario: Refresh a listing without invalidating earlier offers

```gherkin
Given the client has an unexpired quote for Max Verstappen in "Monza Race 2024"
When the client refreshes the event listing before that quote expires
Then the selection has a new quote document ID
And the earlier quote remains usable until its own expiry or event closure
```

### Requirement: Isolate provider formats and preserve imported identities

The system SHALL load the initial mock provider without external API credentials or connectivity and expose only application-owned event/participant identities. Reimporting the same provider/session/driver keys SHALL preserve public document IDs and recorded outcomes. A replacement provider implementing the catalog boundary SHALL produce the same public response contract without changing placement or outcome behavior. This SHALL NOT imply cross-provider real-world event deduplication.

#### Scenario: Start with only local mock fixtures

```gherkin
Given no external F1 API is reachable
When the service starts with the mock provider
Then events from multiple years, countries, and session types can be listed with complete driver markets
And the catalog includes finished and unfinished events
```

#### Scenario: Preserve catalog identity and closure on reimport

```gherkin
Given "Monza Race 2024" has known event and participant document IDs and a recorded outcome
When the same provider catalog is imported again
Then the event and participant document IDs are unchanged
And the event remains closed with the same outcome
```

#### Scenario: Substitute a provider through the existing boundary

```gherkin
Given a contract-test replacement provider supplies normalized sessions and participants
When the client lists events using that provider
Then the response satisfies the same event and driver-market contract
And bets can reference its application-owned event and participant document IDs
```

### Requirement: Never return unusable quotes as a successful response

If catalog retrieval or quote persistence fails, the system SHALL return a sanitized Strapi-style `503` error with code `SERVICE_UNAVAILABLE`, not a successful response containing unpersisted quotes. Listing failure SHALL NOT change balances.

#### Scenario Outline: Fail safely when listing cannot complete

```gherkin
Given "<dependency>" is unavailable during event listing
When the client lists events
Then a Strapi-style error is returned with status 503, name "ServiceUnavailableError", and code "SERVICE_UNAVAILABLE"
And no successful quote response is returned
And every user's balance is unchanged

Examples:
  | dependency        |
  | provider          |
  | quote persistence |
```
