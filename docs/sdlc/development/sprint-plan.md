# Sprint Plan

> Maintained by QuorQ AI SDLC. Text between `sdlc:auto` markers is regenerated; anything outside them is yours and is kept.

<!-- sdlc:auto:start sprints -->
## Sprint 1: Sprint 1

Stand up sign-in, session handling and role-based access control

Capacity: 20 points · Committed: 16

| Key | Type | Title | Points | Role | Depends on |
|---|---|---|---|---|---|
| US-001 | Story | Sign in with email and password | 8 | backend-agent | — |
| ↳ US-001-T1 | Task | Add users and sessions schema and migration | — | backend-agent | — |
| ↳ US-001-T2 | Task | Implement POST /auth/login with password hashing and session issuance | — | backend-agent | — |
| ↳ US-001-T3 | Task | Implement GET /auth/me and session validation middleware | — | backend-agent | — |
| ↳ US-001-T4 | Task | Build React sign-in screen wired to login API | — | frontend-agent | — |
| US-002 | Story | Sign out and session expiry | 3 | backend-agent | US-001 |
| US-003 | Story | Role-based access to staff and manager actions | 5 | backend-agent | US-001 |

## Sprint 2: Sprint 2

Manager user administration and storage location records

Capacity: 20 points · Committed: 13

| Key | Type | Title | Points | Role | Depends on |
|---|---|---|---|---|---|
| US-004 | Story | Manage warehouse user accounts | 8 | backend-agent | US-001, US-003 |
| ↳ US-004-T1 | Task | Implement POST /users and GET /users endpoints | — | backend-agent | — |
| ↳ US-004-T2 | Task | Implement deactivate and set-password endpoints | — | backend-agent | — |
| ↳ US-004-T3 | Task | Build manager user-management screen in React | — | frontend-agent | — |
| US-008 | Story | Manage storage location records | 5 | backend-agent | US-003 |

## Sprint 3: Sprint 3

Item catalog: create/edit, manual entry, search and location assignment

Capacity: 20 points · Committed: 20

| Key | Type | Title | Points | Role | Depends on |
|---|---|---|---|---|---|
| US-005 | Story | Create and edit catalog items | 8 | backend-agent | US-008 |
| ↳ US-005-T1 | Task | Add items schema and migration with unique SKU constraint | — | backend-agent | — |
| ↳ US-005-T2 | Task | Implement POST /items and PUT /items/{id} with validation | — | backend-agent | — |
| ↳ US-005-T3 | Task | Build manager item create/edit form in React | — | frontend-agent | — |
| US-006 | Story | Enter SKU and quantity manually | 3 | frontend-agent | US-005 |
| US-007 | Story | Search and browse the catalog | 5 | frontend-agent | US-005 |
| US-009 | Story | Assign an item to a storage location | 2 | backend-agent | US-005, US-008 |
| US-011 | Story | View on-hand stock by item | 2 | frontend-agent | US-005 |

## Sprint 4: Sprint 4

Real-time stock overview and direct stock-count adjustments with audit trail

Capacity: 20 points · Committed: 16

| Key | Type | Title | Points | Role | Depends on |
|---|---|---|---|---|---|
| US-010 | Story | View the stock overview screen | 5 | frontend-agent | US-005, US-009 |
| US-012 | Story | View stock by storage location | 3 | frontend-agent | US-008, US-009 |
| US-015 | Story | Adjust an item's on-hand count | 5 | backend-agent | US-005 |
| US-016 | Story | Record who adjusted stock and when | 3 | backend-agent | US-015 |

## Sprint 5: Sprint 5

Camera barcode scanning to find and update stock

Capacity: 20 points · Committed: 13

| Key | Type | Title | Points | Role | Depends on |
|---|---|---|---|---|---|
| US-013 | Story | Scan a barcode to find an item | 8 | frontend-agent | US-005, US-006 |
| ↳ US-013-T1 | Task | Integrate browser camera barcode-scanning library in React | — | frontend-agent | — |
| ↳ US-013-T2 | Task | Wire scan result to GET /items/lookup with no-match handling | — | frontend-agent | — |
| ↳ US-013-T3 | Task | Build manual entry fallback UI for camera-unavailable cases | — | frontend-agent | — |
| US-014 | Story | Scan to update an item's stock count | 5 | frontend-agent | US-013, US-015 |

## Unscheduled

_Nothing unscheduled._
<!-- sdlc:auto:end sprints -->
