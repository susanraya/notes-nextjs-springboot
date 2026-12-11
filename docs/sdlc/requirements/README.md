# Product Requirements

> Maintained by QuorQ AI SDLC. Text between `sdlc:auto` markers is regenerated; anything outside them is yours and is kept.

<!-- sdlc:auto:start narrative -->
## Summary

### REQ-TECHSTACK · approved · source: requirements:technology-stack

Technology stack approved by the product owner; design must use exactly these, no substitutions.

- Backend: Spring Boot 4.1
- Cloud: AWS -- app only needs static-file hosting to desktop/mobile browsers, cheap and reliable at any traffic level, far beyond what a single-user tool needs.
- Database: PostgreSQL 16 -- the product itself needs no database since notes are browser-only with no server backup/sync; Postgres is provisioned because the build platform expects one, as a reliable default if server-side backup is added later.
- Frontend: Next.js 15

### REQ-SERVICES · approved · source: requirements:technology-stack

No backend services are required for the app to function; infrastructure is provisioned as platform defaults rather than product needs.

- AWS is used only to serve static files to browsers (desktop and mobile); no app server logic is required.
- PostgreSQL 16 is provisioned because the build platform expects a database, not because the notes app needs one -- notes are stored client-side only.

**Related:** REQ-TECHSTACK

### REQ-SCOPE · approved · source: requirements:scope

Defines what the lightweight notes app will and will not do.

In scope: create a plain-text note with optional title; multi-line free-text body; view all notes most-recent-first; open and edit an existing note; delete a note; live case-insensitive search across titles and bodies; responsive desktop/mobile layout; no login (single private user); notes saved in browser storage on device; no cloud backup/cross-device sync; free, no payments or billing.
Out of scope: rich-text formatting, attachments, and images (plain text only); cloud sync across devices, sharing notes, and collaboration.

### REQ-FEAT-OPENING · approved · source: requirements:functional:Opening the app

Users can start using the app immediately with no account and no cost.

- Start without signing in: open the app and begin creating notes immediately, no account/sign-up/sign-in/credentials; notes belong privately to that browser on that device.
- Free with no billing: every feature available at no cost; no payment, subscription, or billing step is ever presented.

### REQ-FEAT-WRITING · approved · source: requirements:functional:Writing notes

Users can create and edit plain-text notes with an optional title.

- Create a plain-text note: free multi-line text with optional title, line breaks preserved exactly as entered; all characters stored/shown as plain text with no formatting, attachments, or images.
- Edit an existing note: open a saved note, change title or body in an editable form, save to replace previous content; clearing the title and saving leaves the note valid with no title.

### REQ-FEAT-FINDING · approved · source: requirements:functional:Finding notes

Users can browse all notes most-recent-first, open one to read it, and search live.

- View all notes in a list, most recently created or edited at top; empty state shown when there are no notes.
- Open a note to read it: see full title and complete multi-line body as plain text.
- Search notes as you type: live, case-insensitive substring filter over title and body; clearing the box restores the full list; no-matches message shown when nothing matches.

### REQ-FEAT-DELETING · approved · source: requirements:functional:Deleting notes

Users can delete a note after confirming, removing it everywhere it was listed.

- Delete a note with confirmation: a confirmation step is shown; confirming removes the note from both the full and any filtered list so it is no longer retrievable; cancelling keeps the note.

### REQ-FEAT-SAVING · approved · source: requirements:functional:Saving on this device

Notes persist locally in the browser on the current device only, with no backup elsewhere.

- Keep notes on this device: saved in the browser's own storage on the current device, still present after closing/reopening the app in the same browser/device.
- Local-only storage limits: notes live only in this browser, no server backup or sync, no cloud sync/sharing/collaboration; clearing browser data or switching browser/device means notes are not present there.

### NFR-001 · approved · source: requirements:nfr:NFR-001

[privacy] Notes stay private to the browser they were created in.

Notes are kept only in the user's own browser on this device and are never sent to a server or shared with any other user.

### NFR-002 · approved · source: requirements:nfr:NFR-002

[availability] App and notes remain usable fully offline.

Because no server is involved, the app and all saved notes remain available and usable even with no network connection.

### NFR-003 · approved · source: requirements:nfr:NFR-003

[compatibility] Responsive layout usable on desktop and mobile browsers.

The app adapts to both desktop and mobile browser screen sizes so creating, viewing, searching, and deleting notes stay usable on either.

### NFR-004 · approved · source: requirements:nfr:NFR-004

[performance] Search filters the note list live as the user types.

The note list updates live as the user types in the search box, showing matching notes without a separate search step.

### NFR-005 · approved · source: requirements:nfr:NFR-005

[availability] (accepted risk) No backup or cross-device sync.

There is no server-side backup, cloud sync, or cross-device sharing. Clearing browser data or switching browser/device loses the notes; this is an accepted risk given the no-backup principle.
<!-- sdlc:auto:end narrative -->

<!-- sdlc:auto:start summary -->
**Requirements version:** v1  
**Delivery scope:** lightweight  
**Approved:** 2026-12-11

**Capabilities in scope:** Create a plain-text note with an optional title, Multi-line free-text note body, View all notes in a list, most recent first, Open and edit an existing note, Delete a note, Live case-insensitive search across titles and bodies, Responsive layout for desktop and mobile browsers, No login — single private user, Notes saved in the browser's own storage on that device, No cloud backup or cross-device sync, Free to use, no payments or billing

**Approved technology stack:**

| Layer | Choice | Rationale |
|---|---|---|
| backend | Spring Boot | — |
| cloud | AWS | The app only needs to be served as static files to desktop and mobile browsers, which AWS does cheaply and reliably at any traffic level. It is the platform's default and scales far beyond anything a single-user notes tool will ask of it, so hosting will never be the thing that limits you. |
| database | PostgreSQL | Your requirement is explicit that notes are stored only in the user's browser with no server backup or sync, so the product itself does not need a database to work. PostgreSQL is provisioned because the build platform expects one, and it is the reliable default to have ready should you ever decide to add server-side backup later. |
| frontend | Next.js | — |
<!-- sdlc:auto:end summary -->

<!-- sdlc:auto:start epics -->
## EPIC-001: Creating and Editing Notes

A single private user can create new plain-text notes and edit existing ones. Each note is free multi-line plain text with an optional title. Rich-text formatting, attachments, and images are out of scope — notes are plain text only.

### US-001: Create a plain-text note with an optional title

**Priority:** critical

> As a notes user, I want to create a new note with free multi-line text and an optional title, so that I can quickly capture my thoughts in a simple place.

| ID | Given | When | Then |
|---|---|---|---|
| AC-001 | I am on the app with no note open | I choose to create a new note, type body text, and save | the note is saved and appears in my note list |
| AC-002 | I am creating a note | I leave the title field empty and enter only body text and save | the note is saved successfully with no title, confirming the title is optional |
| AC-003 | I am creating a note | I type body text across several lines with line breaks | the note preserves the multi-line layout exactly as entered |
| AC-004 | I am creating a note | I type any characters including letters, numbers, and punctuation | the text is stored and displayed as plain text with no formatting, attachments, or images applied |

### US-002: Open and edit an existing note

**Priority:** high

> As a notes user, I want to open an existing note and change its title or body, so that I can keep my notes up to date without recreating them.

| ID | Given | When | Then |
|---|---|---|---|
| AC-005 | I have one or more saved notes | I open a note from the list | its current title and full multi-line body are shown in an editable form |
| AC-006 | I have opened a note for editing | I change the title or body and save | the updated content replaces the previous content for that note |
| AC-007 | I have opened a note that previously had a title | I clear the title and save | the note is saved with no title and remains valid |
| AC-008 | Assumption: editing existing notes is confirmed scope alongside creating them | I edit and save a note | the saved change is reflected immediately in the note list |

## EPIC-002: Viewing and Finding Notes

The user sees all notes in a list ordered most recent first, can open any note to view it, and can find notes using a live case-insensitive search.

### US-003: View all notes in a list, most recent first

**Priority:** critical

> As a notes user, I want to see all my notes in a single list with the most recent at the top, so that I can quickly find what I most recently worked on.

| ID | Given | When | Then |
|---|---|---|---|
| AC-009 | I have several saved notes | I open the app | all my notes are shown in a list |
| AC-010 | Assumption: the list is ordered by most recently created or edited first | I view the list | notes appear ordered with the most recently created or edited note at the top |
| AC-011 | I create a new note or edit an existing one | I return to the list | that note moves to the top of the list as the most recent |
| AC-012 | I have no saved notes | I open the app | an empty state is shown indicating there are no notes yet |

### US-004: Open a note to view its full content

**Priority:** high

> As a notes user, I want to open a note from the list and read its full title and body, so that I can review a note's complete contents.

| ID | Given | When | Then |
|---|---|---|---|
| AC-013 | I am viewing the note list | I select a note | its full title and complete multi-line body are displayed as plain text |

### US-005: Live case-insensitive search across titles and bodies

**Priority:** high

> As a notes user, I want to type into a search box and have the list filter as I type, so that I can find a note without scrolling through all of them.

| ID | Given | When | Then |
|---|---|---|---|
| AC-014 | I have multiple notes | I type text into the search box | the list updates live to show only notes whose title or body contains that text |
| AC-015 | Assumption: search is a simple case-insensitive substring match over title and body | I type text in any mix of upper and lower case | notes matching the text regardless of case are shown |
| AC-016 | I have typed a search term | I clear the search box | the full note list (most recent first) is shown again |
| AC-017 | I have typed a search term that matches no notes | the list is filtered | an indication that no notes match is shown |

## EPIC-003: Deleting Notes

The user can delete a note they no longer need.

### US-006: Delete a note

**Priority:** high

> As a notes user, I want to delete a note I no longer need, so that I can keep my note list uncluttered.

| ID | Given | When | Then |
|---|---|---|---|
| AC-018 | I have a saved note | I choose to delete it and confirm the deletion | the note is removed from the list and is no longer retrievable |
| AC-019 | I have chosen to delete a note | a confirmation step is presented and I cancel it | the note is kept and remains in the list |
| AC-020 | I delete a note while a search filter is active | the deletion completes | the note disappears from both the filtered and full list |

## EPIC-004: Local Storage and Persistence

Notes are stored only in the user's own browser on the current device. There is no server-side backup, no cloud sync, and no cross-device sharing. Clearing browser data or switching device or browser loses the notes, which is acceptable given the no-backup principle.

### US-007: Persist notes in the browser on this device

**Priority:** critical

> As a notes user, I want my notes to remain available when I reopen the app on the same browser and device, so that I don't lose my notes between sessions.

| ID | Given | When | Then |
|---|---|---|---|
| AC-021 | Assumption: notes persist in the browser's own storage (e.g. localStorage/IndexedDB) on this device | I create notes, close the browser, and reopen the app in the same browser on the same device | my previously saved notes are still present |
| AC-022 | My notes are stored only in this browser | I open the app with no network connection | my notes are still available because no server is involved |

### US-008: Understand that clearing browser data or switching device loses notes

**Priority:** medium

> As a notes user, I want to understand that my notes live only in this browser and are not backed up, so that I have correct expectations and am not surprised by data loss.

| ID | Given | When | Then |
|---|---|---|---|
| AC-023 | Assumption: there is no server backup or cross-device sync, which is acceptable per the no-backup principle | I clear my browser data or open the app on a different browser or device | the notes are not present there, consistent with the stated no-backup behaviour |
| AC-024 | The app stores data only locally | I use the app | no cloud sync, sharing, or collaboration features are offered, as these are out of scope |

## EPIC-005: Access, Platform and Availability

The app is a responsive web app usable on desktop and mobile browsers, requires no login for its single private user, and is free with no payments or billing. No native app is provided.

### US-009: Use the app on desktop and mobile browsers

**Priority:** high

> As a notes user, I want the app to work and adapt on both desktop and mobile browser screen sizes, so that I can use my notes wherever I am.

| ID | Given | When | Then |
|---|---|---|---|
| AC-025 | Assumption: delivered as a responsive web app, no native app | I open the app in a desktop browser | the layout is usable and the note list, editor, and search are accessible |
| AC-026 | I open the app on a mobile browser | the smaller screen is detected | the layout adapts responsively so creating, viewing, searching, and deleting notes remain usable |

### US-010: Use the app without login as a single private user

**Priority:** high

> As a notes user, I want to use the app immediately with no account or sign-in, so that I can keep notes privately on my own device without barriers.

| ID | Given | When | Then |
|---|---|---|---|
| AC-027 | The app has no accounts or login | I open the app for the first time | I can immediately start creating notes with no sign-up, sign-in, or credentials required |
| AC-028 | Notes are stored only in my own browser on this device | I use the app | my notes are private to that browser and are not shared with any other user |

### US-011: Use the app free of charge

**Priority:** medium

> As a notes user, I want to use all features without paying, so that I can take notes without any cost or billing.

| ID | Given | When | Then |
|---|---|---|---|
| AC-029 | Assumption: the app is free with no payments, accounts, or billing of any kind | I use any feature of the app | no payment, subscription, or billing step is ever presented |
<!-- sdlc:auto:end epics -->
