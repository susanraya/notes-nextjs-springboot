<!-- sdlc:auto:start adr -->
# ADR-0001: Use Next.js 15 for Frontend

Status: Accepted  
Date: 2026-12-11

## Context and Problem Statement

Which Frontend technology does the project use? Decided in architecture v1.

## Considered Options

- Next.js 15
- Plain React SPA
- SvelteKit

## Decision Outcome

Chosen option: Next.js 15, because Built and exported as a static responsive site; implements all note capabilities client-side (editor, most-recent-first list, live search, delete) and persists to browser storage, so it runs fully offline with no backend round-trips.

## Consequences

Used in static-export mode (no SSR/API routes needed for this single-user, server-less feature set); server-side rendering strengths of Next.js are intentionally unused here.
<!-- sdlc:auto:end adr -->