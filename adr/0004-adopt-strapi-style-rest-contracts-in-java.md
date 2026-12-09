# ADR-0004: Adopt a bounded Strapi-style REST contract in Java

- Status: accepted
- Date: 2026-12-09
- Originating change: `build-f1-betting-backend`

## Context

The user requested the conventions in the Strapi REST documentation as the API specification while retaining the Java backend. The assignment requires only listing events, placing bets, and submitting supplied outcomes. General content CRUD and CMS lifecycle features would broaden that scope and permit unsafe mutations of financial records.

## Considered Options

- Implement a documented subset of Strapi 5 REST conventions in Spring MVC.
- Design an unrelated custom JSON contract.
- Run Strapi CMS or reproduce its complete content API.

## Decision

Use `/api/...` resource routes, `data`-wrapped write bodies, flattened Strapi 5 document responses, `meta` and page-pagination metadata, and the Strapi-style `data: null` error envelope. Expose stable string `documentId` references alongside numeric document IDs.

Limit business operations to `GET /api/events`, `POST /api/bets`, and `POST /api/event-outcomes`. Support the specified equality filters and bounded page pagination, rejecting unsupported query features. Embed each event's driver market by default because the assignment requires it.

Keep the transport DTOs and error mapping separate from the domain. Publish an OpenAPI description of this concrete supported subset. Do not install Strapi CMS, add generic update/delete routes, claim full Strapi client compatibility, or inherit publication, localization, population, or plugin behavior.

## Consequences

- Good: Clients receive the conventions the user requested without changing the approved Java runtime.
- Good: Explicitly bounded operations prevent arbitrary changes to bets, balances, or recorded winners.
- Good: A concrete OpenAPI contract can state the supported fields, headers, response codes, and query grammar precisely.
- Bad: Compatibility is intentionally partial: always-embedded markets and restricted query features differ from general Strapi content APIs.
- Bad: Clients must use the documented subset rather than assuming any Strapi SDK or CMS feature will work unchanged.
- Follow-up: Keep the OpenAPI contract, executable behavior specifications, and controller serialization tests aligned.
