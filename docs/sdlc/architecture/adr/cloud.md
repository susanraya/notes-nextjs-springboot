<!-- sdlc:auto:start adr -->
# ADR-0004: Use AWS for Cloud

Status: Accepted  
Date: 2026-12-11

## Context and Problem Statement

Which Cloud technology does the project use? Decided in architecture v1.

## Considered Options

- AWS
- Netlify
- Vercel

## Decision Outcome

Chosen option: AWS, because Serves the responsive app cheaply and reliably as static files via S3 + CloudFront to desktop and mobile browsers at any traffic a single-user tool will reach, and hosts the provisioned backend and database.

## Consequences

Minor overhead of running an unused backend and database instance to honour the approved stack; static hosting itself is near-zero cost.
<!-- sdlc:auto:end adr -->