# Developer Guide

> Maintained by QuorQ AI SDLC. Text between `sdlc:auto` markers is regenerated; anything outside them is yours and is kept.

<!-- sdlc:auto:start status -->
_Up to date._
<!-- sdlc:auto:end status -->

<!-- sdlc:auto:start source -->
Generated from commit `d1a5f64` · model `claude-sonnet-5`
<!-- sdlc:auto:end source -->

<!-- sdlc:auto:start overview -->
This repository holds a generated "notes" app as two separate applications that share one Git history: a Next.js 15 frontend (statically exported) that implements the approved, reviewed screens for a private, local, plain-text notes list with search, currently running on seeded sample data; and a Spring Boot 4 (Java 21, Maven) backend that currently exposes only a health check, since no backend architecture had been approved when the repo was generated. The frontend talks to the backend through a typed client generated from the backend's OpenAPI document, and the backend falls back to an in-memory H2 database when no PostgreSQL connection is configured.
<!-- sdlc:auto:end overview -->

<!-- sdlc:auto:start prerequisites -->
- Node.js (for npm and the frontend toolchain)
- Java 21 (the backend's Maven wrapper requires it)
- Docker and Docker Compose (for the PostgreSQL service in docker-compose.yml, and for building the backend's Docker image)
- No local Maven install needed — use the bundled mvnw/mvnw.cmd wrapper
<!-- sdlc:auto:end prerequisites -->

<!-- sdlc:auto:start setup -->
1. Clone the repository.
2. Install frontend dependencies: cd frontend && npm install
3. (Optional) Start a local PostgreSQL database: docker-compose up -d db — the backend otherwise falls back to an in-memory H2 database automatically.
4. From backend/, run the backend with the Maven wrapper: sh mvnw spring-boot:run (serves on http://localhost:8000 by default).
5. From frontend/, run the frontend dev server: npm run dev (defaults to calling the API at http://localhost:8000 unless NEXT_PUBLIC_API_BASE_URL is set).
6. If the backend's API surface changes, regenerate the frontend's typed client with: npm run gen:api (run from frontend/).
<!-- sdlc:auto:end setup -->

<!-- sdlc:auto:start run -->
| Name | Command | Description |
|---|---|---|
| frontend dev | `cd frontend && npm run dev` | Starts the Next.js development server for the approved screens. |
| frontend build | `cd frontend && npm run build` | Builds the static export into frontend/out/ (no typecheck or lint runs as part of this). |
| frontend preview | `cd frontend && npm run preview` | Serves the built out/ directory on 127.0.0.1:4173. |
| frontend typecheck | `cd frontend && npm run typecheck` | Runs tsc --noEmit over the frontend, since the build itself skips type checking. |
| frontend gen:api | `cd frontend && npm run gen:api` | Exports the backend's OpenAPI document and regenerates frontend/src/api/schema.ts from it. |
| backend run | `cd backend && sh mvnw spring-boot:run` | Starts the Spring Boot API locally on PORT 8000 (overridable via HOST/PORT env vars). |
| db up | `docker-compose up -d db` | Starts a local PostgreSQL 16 instance for the backend to use. |
<!-- sdlc:auto:end run -->

<!-- sdlc:auto:start structure -->
| Path | Purpose |
|---|---|
| `frontend/` | Next.js 15 static-export app implementing the approved notes screens, currently on seeded sample data. |
| `frontend/src/api` | The generated/typed API client (client.ts) and OpenAPI-derived schema (schema.ts) used to call the backend. |
| `frontend/src/blocks` | Reusable page and UI composition components (forms, lists, tables, pages, theming) the screens are built from. |
| `frontend/src/lib` | Shared utilities: API base URL/session-token helpers (api.ts), UI primitives (ui.tsx), icons, navigation. |
| `frontend/e2e` | Playwright end-to-end acceptance tests and support helpers. |
| `backend/` | Spring Boot (Java 21, Maven) service; currently only a health check and stub classes. |
| `backend/src/main/java/app` | Application entry point, health controller, database URL environment post-processor, web config, and stubs. |
| `backend/src/test/java/app` | Backend unit tests and the OpenApiExport test used to generate the OpenAPI document for the frontend. |
| `backend/docker` | HealthCheck.java, a minimal Java-based container healthcheck (no curl/wget in the runtime image). |
| `.devcontainer/` | VS Code/Codespaces devcontainer configuration. |
| `.quorq/` | Platform metadata (handoff.json) for the Quorq AI SDLC platform. |
<!-- sdlc:auto:end structure -->

<!-- sdlc:auto:start conventions -->
- Frontend is a fully static export (next.config.ts sets output: "export"): no server components, route handlers, or server actions — every page is a client component.
- Frontend build intentionally skips typecheck/lint (ignoreBuildErrors, ignoreDuringBuilds); npm run typecheck and npm run lint are the enforced gates instead.
- All API calls go through the generated client in frontend/src/api/client.ts (from schema.ts), never raw fetch, per frontend/src/lib/api.ts.
- Session auth token is stored in localStorage and sent as a bearer token ahead of a shared project-id bearer baked in at build time.
- Backend Java code is formatted/enforced via Spotless (Google Java Format) and Checkstyle (backend/checkstyle.xml).
- Backend uses Hibernate ddl-auto=update (additive only) with globally quoted identifiers; no migration tool is in place yet.
- Backend falls back to H2 in-memory DB when no PostgreSQL DATABASE_URL is provided, enabling tests/e2e without a database server.
- Frontend formatting/linting via Prettier and ESLint flat config (eslint.config.js).
<!-- sdlc:auto:end conventions -->

<!-- sdlc:auto:start testing -->
| Name | Command | Description |
|---|---|---|
| frontend unit tests | `cd frontend && npm test` | Runs Vitest component tests colocated with the components they cover. |
| frontend e2e tests | `cd frontend && npm run test:e2e` | Runs Playwright acceptance tests from frontend/e2e; builds/serves the app and boots the backend locally unless E2E_BASE_URL is set. |
| e2e browser install | `cd frontend && npm run test:e2e:install` | Installs the Chromium browser Playwright needs before the first e2e run. |
| frontend lint | `cd frontend && npm run lint` | Runs ESLint over the frontend app (a gate during development). |
| backend tests | `cd backend && sh mvnw test` | Runs backend unit/integration tests (JUnit via Surefire, with JaCoCo coverage). |
| backend style checks | `cd backend && sh mvnw checkstyle:check spotless:check` | Verifies Java code style and formatting. |
<!-- sdlc:auto:end testing -->

<!-- sdlc:auto:start troubleshooting -->
| Problem | Solution |
|---|---|
| Backend fails to connect to PostgreSQL on startup. | Run docker-compose up -d db to start the local Postgres service, or omit DATABASE_URL entirely — the backend's DatabaseUrlEnvironmentPostProcessor falls back to an in-memory H2 database. |
| `npm run build` succeeds locally but TypeScript/ESLint errors show up in `tsc`/`eslint`. | next.config.ts disables typecheck/lint during build on purpose; run `npm run typecheck` and `npm run lint` separately and fix issues before relying on the static export. |
| Playwright e2e tests fail immediately with a missing browser error. | Run `npm run test:e2e:install` once to fetch Chromium before `npm run test:e2e`. |
| Frontend calls to the API fail or hit the wrong host. | Set NEXT_PUBLIC_API_BASE_URL (and NEXT_PUBLIC_API_PROJECT_ID if required) before building/running the frontend; it otherwise defaults to http://localhost:8000. |
| Backend container's Docker HEALTHCHECK seems to hang or fail. | The image has no curl/wget; it uses the custom /usr/local/bin/aisdlc-health script running backend/docker/HealthCheck.java against GET /health — ensure the app has had its ~90s start period before expecting a healthy status. |
<!-- sdlc:auto:end troubleshooting -->
