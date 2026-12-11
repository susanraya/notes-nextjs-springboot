# Planning

> Maintained by QuorQ AI SDLC. Text between `sdlc:auto` markers is regenerated; anything outside them is yours and is kept.

<!-- sdlc:auto:start narrative -->
### EPIC-001 · approved · source: planning:EPIC-001

Lets the single private user create new plain-text notes and edit existing ones, with an optional title and free multi-line body.

Scope: notes are plain text only; rich-text formatting, attachments, and images are explicitly out of scope. Covers both creating new notes and editing existing ones.

**Related:** US-001, US-002

### EPIC-002 · approved · source: planning:EPIC-002

Covers seeing all notes in a single list ordered most-recent-first, opening any note to view it, and finding notes via live case-insensitive search.

Includes list display and ordering, full-note viewing, and live search filtering across titles and bodies.

**Related:** US-003, US-004, US-005

### EPIC-003 · approved · source: planning:EPIC-003

Lets the user delete a note they no longer need.

Covers deletion with a confirmation step and removal from both filtered and full lists.

**Related:** US-006

### EPIC-004 · approved · source: planning:EPIC-004

Notes are stored only in the user's own browser on the current device, with no server-side backup, cloud sync, or cross-device sharing.

Persistence relies on in-browser storage (e.g. localStorage/IndexedDB) on the current device only; clearing browser data or switching device/browser loses notes, which is stated as acceptable under the no-backup principle.

**Related:** US-007, US-008

### EPIC-005 · approved · source: planning:EPIC-005

The app is a responsive web app usable on desktop and mobile browsers, requires no login for its single private user, and is free with no payments or billing.

No native app is provided; delivery is web-only, responsive across desktop/mobile, with no accounts, sign-in, or billing of any kind.

**Related:** US-009, US-010, US-011

### PLAN-SPRINT-1 · approved · source: planning:Sprint 1

Sprint 1 goal: build the foundational local storage layer plus core note creation, listing, editing and single-note viewing.

Capacity: 20 points. Part of approved plan v1. The input lists plan backlog items (epics and stories with points/role) but does not explicitly state which individual items are assigned to this sprint versus Sprint 2; related_ids above reflect the epics/stories whose scope matches this sprint's stated goal, not a confirmed per-item sprint assignment from the input.

**Related:** EPIC-001, EPIC-002, US-001, US-002, US-003, US-004, US-005

### PLAN-SPRINT-2 · approved · source: planning:Sprint 2

Sprint 2 goal: deliver live search, delete with confirmation, no-backup messaging, and responsive layout polish.

Capacity: 20 points. Part of approved plan v1. As with Sprint 1, the input does not explicitly confirm per-item sprint assignment; related_ids above reflect items whose scope matches this sprint's stated goal.

**Related:** EPIC-003, EPIC-004, EPIC-005, US-006, US-007, US-008, US-009, US-010, US-011
<!-- sdlc:auto:end narrative -->
