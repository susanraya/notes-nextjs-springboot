<!-- sdlc:auto:start adr -->
# ADR-0003: Use PostgreSQL 16 for Database

Status: Accepted  
Date: 2026-12-11

## Context and Problem Statement

Which Database technology does the project use? Decided in architecture v1.

## Considered Options

- PostgreSQL 16
- None

## Decision Outcome

Chosen option: PostgreSQL 16, because Provisioned because the build platform expects a database and as the reliable default should server-side backup be added later; it stores no product data because notes live only in the browser.

## Consequences

An idle, cost-only resource in this release; kept as the smallest instance to minimise spend while satisfying the approved stack.
<!-- sdlc:auto:end adr -->