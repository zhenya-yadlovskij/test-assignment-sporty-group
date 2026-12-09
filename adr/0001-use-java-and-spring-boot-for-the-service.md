# ADR-0001: Use Java and Spring Boot for the betting service

- Status: accepted
- Date: 2026-12-09
- Originating change: `build-f1-betting-backend`

## Context

The assignment needs a REST service spanning event discovery, bet placement, outcome processing, and persistence. The user selected Java as the main stack, requested the latest generally available Java release rather than an older LTS baseline, and approved Spring Boot and Maven. There is no existing application runtime to preserve.

## Considered Options

- A Java/Spring Boot application using the latest GA Java baseline and pinned dependencies.
- A Java/Spring Boot application on an older LTS-only baseline.
- A Node.js/Strapi CMS application.

## Decision

Use one Java/Spring Boot application built with Maven. Select the latest GA Java release at the baseline decision, exclude preview/early-access features, and pin the actual JDK, framework, wrapper, and container versions for reproducible builds rather than resolving a moving “latest” version on each build.

The current verified baseline is Java 27 with Spring Boot 4.2.0; the design records the exact JDK and Maven pins. Use Spring MVC for HTTP, JUnit for Java tests, and a containerized build path alongside the Maven Wrapper.

This satisfies the user's runtime direction without introducing a second application platform merely to imitate Strapi's API conventions. Subsequent compatible dependency upgrades do not change this architectural choice.

## Consequences

- Good: One runtime and application process keep development, deployment, and transaction coordination straightforward.
- Good: Framework and Maven dependency management supply established HTTP, validation, database, migration, and testing integrations.
- Bad: A non-LTS Java baseline requires more frequent runtime maintenance than an LTS-only policy.
- Bad: The current Java 17 host cannot build the selected baseline without a matching JDK or containerized toolchain.
- Follow-up: Resolve and verify exact image versions and run a real dependency/build smoke test before claiming the implementation is runnable.
