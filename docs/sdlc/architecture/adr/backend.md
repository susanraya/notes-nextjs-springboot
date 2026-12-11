<!-- sdlc:auto:start adr -->
# ADR-0002: Use Spring Boot 4.1 for Backend

Status: Accepted  
Date: 2026-12-11

## Context and Problem Statement

Which Backend technology does the project use? Decided in architecture v1.

## Considered Options

- Spring Boot 4.1
- No backend
- Node/Express

## Decision Outcome

Chosen option: Spring Boot 4.1, because Provisioned per the approved stack and the build platform; exposes only a health endpoint and is wired to the provisioned database as a future home for optional server-side backup.

## Consequences

Carries no note data in this scope, so it is deployed as a minimal single instance; its REST/persistence strengths are held in reserve rather than exercised now.
<!-- sdlc:auto:end adr -->