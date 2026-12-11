# Architecture

> Maintained by QuorQ AI SDLC. Text between `sdlc:auto` markers is regenerated; anything outside them is yours and is kept.

<!-- sdlc:auto:start narrative -->
## Overview

### ARCH-OVERVIEW · approved · source: architecture:summary

Approved v1 architecture for a single-user, login-free personal notes app that stores all note data client-side in the browser, with no backup, cloud sync, or cross-device sharing, so it works fully offline.

Delivered as a responsive Next.js 15 web frontend handling create/edit, most-recent-first list, live case-insensitive search, and delete with confirmation, all persisted to browser localStorage. The approved stack also provisions a Spring Boot 4.1 backend and PostgreSQL 16 database because the build platform expects them, but note data never routes through them in this scope -- they are kept minimal (health endpoint only, unused database) so server-side backup could be added later without being designed or built now.

### ARCH-COMP-WEBAPP · approved · source: architecture:component:web_app

The Notes Web App is the single-page Next.js 15 frontend that implements every note capability client-side.

Responsive single-page experience: create/edit plain-text notes, list most-recent-first, live case-insensitive search, delete with confirmation, and read/write all notes to browser storage. No login required; works fully offline.

### ARCH-COMP-BROWSERSTORE · approved · source: architecture:component:browser_store

Browser Local Storage (the localStorage Web API) is the sole persistence layer, on-device only, with no server or network involved.

Notes survive closing and reopening the app in the same browser on the same device via localStorage. Clearing browser data or switching device loses the notes -- this is an accepted limitation consistent with the no-backup, this-device-only principle.

### ARCH-COMP-API · approved · source: architecture:component:api

A Spring Boot 4.1 backend is provisioned by the approved stack/build platform but exposes only a health endpoint and does not store, back up, or sync notes.

Kept intentionally minimal as a future home for optional server-side backup. Note storage remains client-only per the no-backup requirement; this component is not on the note-feature critical paths.

### ARCH-COMP-DB · approved · source: architecture:component:db

A PostgreSQL 16 database is provisioned because the build platform expects one and as a reliable default for future server-side backup, but it holds no product data in this scope.

Notes never leave the browser, so the database is unused for actual note storage at this time -- it exists only as infrastructure readiness for a possible future feature.

### ARCH-PATH-CREATE-EDIT · approved · source: architecture:critical_path:Create or edit a note

Describes the create/edit flow: user enters an optional title and multi-line plain-text body, and on save the note is written to browser storage with timestamps.

Line breaks and all characters are preserved verbatim as plain text. An empty title is valid. Created/updated timestamps are recorded at save time.

### ARCH-PATH-LIST-SEARCH · approved · source: architecture:critical_path:List and live search

On load, all notes are read from browser storage, sorted most-recently-created-or-edited first, and rendered (or an empty state shown).

As the user types, the list filters live by case-insensitive substring match over title and body; clearing the search box restores the full list; a no-match state shows a message.

### ARCH-PATH-DELETE · approved · source: architecture:critical_path:Delete a note with confirmation

Deleting a note requires a confirmation step before removal.

Confirming removes the note from browser storage so it disappears from both the full list and any active filtered list, and is no longer retrievable. Cancelling keeps the note unchanged.

### ARCH-ENTITY-NOTE · approved · source: architecture:entity:note_client_model

The sole data entity is a client-side note model held entirely in the browser.

Fields: id, title, body, created_at, updated_at. This model exists only in browser storage; there is no corresponding server-side schema in use.

### ARCH-ENDPOINT-HEALTH · approved · source: architecture:endpoint:GET /health

The only backend endpoint is a liveness/readiness health check on the provisioned Spring Boot service.

Returns service status; explicitly not used by any note feature. Confirms the backend is provisioned but functionally idle for product purposes.

### ARCH-DEPLOY-NODES · approved · source: architecture:deployment_nodes

Three deployment nodes are defined: a static site for the frontend, a provisioned backend service, and a provisioned database, all on AWS.

Static Site: Next.js 15 static export hosted on AWS S3 with CloudFront CDN. Backend Service (provisioned): Spring Boot 4.1 on AWS ECS Fargate or Elastic Beanstalk, single small instance. PostgreSQL Database (provisioned): AWS RDS for PostgreSQL 16, smallest instance. Backend and database nodes exist per the approved stack but are not exercised by current note functionality.

### ARCH-TECH-DECISIONS · approved · source: architecture:technology_decisions

Four technology decisions were approved: Next.js 15 frontend, Spring Boot 4.1 backend, PostgreSQL 16 database, and AWS as cloud provider.

Frontend: Next.js 15 (over Plain React SPA or SvelteKit) -- built/exported as a static responsive site, implements all note capabilities client-side and persists to browser storage, runs fully offline with no backend round-trips. Backend: Spring Boot 4.1 (over no backend or Node/Express) -- provisioned per approved stack/build platform, exposes only a health endpoint, wired to the provisioned database as a future home for optional server-side backup. Database: PostgreSQL 16 (no alternative considered) -- provisioned because the build platform expects a database and as the reliable default for future backup; stores no product data today. Cloud: AWS (over Netlify or Vercel) -- serves the responsive app cheaply and reliably as static files via S3 + CloudFront, and hosts the provisioned backend and database.
<!-- sdlc:auto:end narrative -->

<!-- sdlc:auto:start building-blocks -->
## Building Block View

| ID | Name | Technology | Responsibility | Depends on |
|---|---|---|---|---|
| web_app | Notes Web App | Next.js 15 | Responsive single-page notes experience: create/edit plain-text notes, list most-recent-first, live case-insensitive search, delete with confirmation, and read/write all notes to browser storage. No login, works fully offline. | browser_store |
| browser_store | Browser Local Storage | Browser localStorage Web API | On-device persistence of notes in the browser's own storage (localStorage) so notes survive closing and reopening the app in the same browser on the same device. No server, no network. Clearing browser data or switching device loses the notes (accepted). | — |
| api | Backend Service (provisioned) | Spring Boot 4.1 | Provisioned by the approved stack and the build platform; exposes only a health endpoint. It does NOT store, back up or sync notes — note storage is client-only per the no-backup requirement. Kept minimal as a future home for optional server-side backup. | db |
| db | PostgreSQL Database (provisioned) | PostgreSQL 16 | Provisioned because the build platform expects a database and as a reliable default for future server-side backup. Holds no product data in this scope — notes never leave the browser. | — |

```mermaid
graph TD
  c_web_app["Notes Web App"]
  c_browser_store["Browser Local Storage"]
  c_api["Backend Service (provisioned)"]
  c_db["PostgreSQL Database (provisioned)"]
  c_web_app --> c_browser_store
  c_api --> c_db
```
<!-- sdlc:auto:end building-blocks -->

<!-- sdlc:auto:start runtime -->
## Runtime View

### Create or edit a note

User opens the editor, types an optional title and multi-line plain-text body, and saves. On save the note is written to browser storage with created/updated timestamps; line breaks and all characters are preserved verbatim as plain text. An empty title is valid.

- **Components:** web_app, browser_store
- **Modules:** NoteEditor, notesRepository, noteModel
- **Key functions:** saveNote(draft), updateNote(id, changes), readNote(id), nowIso()

```mermaid
sequenceDiagram
  participant U as User
  participant E as NoteEditor
  participant R as notesRepository
  participant S as localStorage
  U->>E: type title and multi-line body
  U->>E: click Save
  E->>R: saveNote(draft)
  R->>R: set id, created/updated timestamps
  R->>S: write notes JSON
  S-->>R: ok
  R-->>E: saved note
  E-->>U: show note in list, most recent first
```

### List and live search

On load the app reads all notes from browser storage, sorts most-recently-created-or-edited first, and renders the list (or an empty state). As the user types, the list filters live by case-insensitive substring over title and body; clearing the box restores the full list; no-match shows a message.

- **Components:** web_app, browser_store
- **Modules:** NoteList, SearchBox, notesRepository, searchFilter
- **Key functions:** loadAllNotes(), sortByRecent(notes), filterNotes(notes, term)

```mermaid
sequenceDiagram
  participant U as User
  participant L as NoteList
  participant R as notesRepository
  participant S as localStorage
  L->>R: loadAllNotes()
  R->>S: read notes JSON
  S-->>R: notes
  R-->>L: notes sorted most recent first
  U->>L: type search term
  L->>L: filterNotes(notes, term) case-insensitive substring
  L-->>U: show matches or no-notes-match message
```

### Delete a note with confirmation

User chooses delete, a confirmation step is shown; confirming removes the note from browser storage so it disappears from both the full and any active filtered list and is no longer retrievable. Cancelling keeps the note.

- **Components:** web_app, browser_store
- **Modules:** NoteList, ConfirmDialog, notesRepository
- **Key functions:** requestDelete(id), deleteNote(id), refreshList()

```mermaid
sequenceDiagram
  participant U as User
  participant D as ConfirmDialog
  participant R as notesRepository
  participant S as localStorage
  U->>D: click Delete
  D-->>U: ask to confirm
  U->>D: confirm
  D->>R: deleteNote(id)
  R->>S: write notes JSON without id
  S-->>R: ok
  R-->>U: note removed from full and filtered list
```
<!-- sdlc:auto:end runtime -->

<!-- sdlc:auto:start deployment-view -->
## Deployment View

| Name | Service | Runtime | Scaling | Environment |
|---|---|---|---|---|
| Static Site (S3 + CloudFront) | Next.js 15 static export | AWS S3 static hosting fronted by CloudFront CDN | CDN-served static assets, effectively unlimited for a single-user tool | dev |
| Backend Service (provisioned) | Spring Boot 4.1 | AWS (ECS Fargate or Elastic Beanstalk), single small instance | Single instance; carries no note traffic in this scope | dev |
| PostgreSQL Database (provisioned) | PostgreSQL 16 | AWS RDS for PostgreSQL 16, smallest instance | Single instance; no product data stored in this scope | dev |

| Source | Target | Protocol |
|---|---|---|
| Static Site (S3 + CloudFront) | Backend Service (provisioned) | HTTPS |
| Backend Service (provisioned) | PostgreSQL Database (provisioned) | JDBC/TLS |

```mermaid
graph LR
  n_Static_Site__S3___CloudFront_["Static Site (S3 + CloudFront)<br/>Next.js 15 static export"]
  n_Backend_Service__provisioned_["Backend Service (provisioned)<br/>Spring Boot 4.1"]
  n_PostgreSQL_Database__provisioned_["PostgreSQL Database (provisioned)<br/>PostgreSQL 16"]
  n_Static_Site__S3___CloudFront_ -->|"HTTPS"| n_Backend_Service__provisioned_
  n_Backend_Service__provisioned_ -->|"JDBC/TLS"| n_PostgreSQL_Database__provisioned_
```
<!-- sdlc:auto:end deployment-view -->

<!-- sdlc:auto:start decisions -->
## Architecture Decisions

| Layer | Choice | ADR |
|---|---|---|
| Frontend | Next.js 15 | [ADR-0001](adr/frontend.md) |
| Backend | Spring Boot 4.1 | [ADR-0002](adr/backend.md) |
| Database | PostgreSQL 16 | [ADR-0003](adr/database.md) |
| Cloud | AWS | [ADR-0004](adr/cloud.md) |
<!-- sdlc:auto:end decisions -->

<!-- sdlc:auto:start links -->
## Related Documents

- [Data Model](data-model.md)
- [API Specification](api/openapi.yaml)
- [Architecture Decision Records](adr/README.md)
<!-- sdlc:auto:end links -->
