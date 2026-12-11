# Sprint Plan

> Maintained by QuorQ AI SDLC. Text between `sdlc:auto` markers is regenerated; anything outside them is yours and is kept.

<!-- sdlc:auto:start sprints -->
## Sprint 1: Sprint 1

Foundational local storage layer plus core note creation, listing, editing and single-note viewing.

Capacity: 20 points · Committed: 20

| Key | Type | Title | Points | Role | Depends on |
|---|---|---|---|---|---|
| US-001 | Story | Create a plain-text note with an optional title | 5 | frontend-agent | US-007 |
| US-002 | Story | Open and edit an existing note | 3 | frontend-agent | US-001, US-003 |
| US-003 | Story | View all notes in a list, most recent first | 5 | frontend-agent | US-001, US-007 |
| US-004 | Story | Open a note to view its full content | 2 | frontend-agent | US-003 |
| US-007 | Story | Persist notes in the browser on this device | 3 | frontend-agent | — |
| US-010 | Story | Use the app without login as a single private user | 1 | frontend-agent | — |
| US-011 | Story | Use the app free of charge | 1 | frontend-agent | — |

## Sprint 2: Sprint 2

Live search, delete with confirmation, no-backup messaging, and responsive layout polish.

Capacity: 20 points · Committed: 14

| Key | Type | Title | Points | Role | Depends on |
|---|---|---|---|---|---|
| US-005 | Story | Live case-insensitive search across titles and bodies | 5 | frontend-agent | US-003 |
| US-006 | Story | Delete a note | 3 | frontend-agent | US-003 |
| US-008 | Story | Understand that clearing browser data or switching device loses notes | 1 | frontend-agent | US-007 |
| US-009 | Story | Use the app on desktop and mobile browsers | 5 | frontend-agent | US-001, US-003, US-005, US-006 |

## Unscheduled

_Nothing unscheduled._
<!-- sdlc:auto:end sprints -->
