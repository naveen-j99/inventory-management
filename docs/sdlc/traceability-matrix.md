# Traceability Matrix

> Maintained by QuorQ AI SDLC. Text between `sdlc:auto` markers is regenerated; anything outside them is yours and is kept.

<!-- sdlc:auto:start legend -->
Built from recorded links, not written by a model: requirement key → plan item (`source_stable_key`) → development ticket (`stable_key`) → the ticket's test steps → the last live deployment that started after the work finished. **AC tests** counts the story's acceptance criteria that have a test case, and those whose test cases all passed in the latest finished E2E run. **Tests** counts the tests written for the story, and **Result** how many last passed, how many failed and when, as of this page's generation; the Documentation tab shows them live.
<!-- sdlc:auto:end legend -->

<!-- sdlc:auto:start matrix -->
| Requirement | Epic | Title | Plan items | Sprint | Design | Code | Commits | Ticket | Test step | Tests | Result | AC tests | Deployed |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| US-001 | EPIC-001 | Sign in with email and password | US-001, US-001-T1, US-001-T2, US-001-T3 | 1 | GET /auth/me, POST /auth/login, api, db, sessions, users | — | — | not started | not run | 0 | No tests | 0/3 tested · 0/3 passing | — |
| US-002 | EPIC-001 | Sign out and session expiry | US-002 | 1 | POST /auth/logout, api, db, sessions | — | — | not started | not run | 0 | No tests | 0/3 tested · 0/3 passing | — |
| US-003 | EPIC-001 | Role-based access to staff and manager actions | US-003 | 1 | api, users | — | — | not started | not run | 0 | No tests | 0/3 tested · 0/3 passing | — |
| US-004 | EPIC-001 | Manage warehouse user accounts | US-004, US-004-T1, US-004-T2, US-004-T3 | 2 | GET /users, POST /users, POST /users/{id}/deactivate, POST /users/{id}/set-password, api, db, sessions, spa, users | — | — | not started | not run | 0 | No tests | 0/3 tested · 0/3 passing | — |
| US-005 | EPIC-002 | Create and edit catalog items | US-005, US-005-T1, US-005-T2, US-005-T3 | 3 | GET /items/{id}, POST /items, PUT /items/{id}, api, db, items, locations, spa | — | — | not started | not run | 0 | No tests | 0/3 tested · 0/3 passing | — |
| US-006 | EPIC-002 | Enter SKU and quantity manually | US-006 | 3 | GET /items/lookup, api, items, spa | — | — | not started | not run | 0 | No tests | 0/3 tested · 0/3 passing | — |
| US-007 | EPIC-002 | Search and browse the catalog | US-007 | 3 | GET /items, api, items, spa | — | — | not started | not run | 0 | No tests | 0/2 tested · 0/2 passing | — |
| US-008 | EPIC-003 | Manage storage location records | US-008 | 2 | GET /locations, POST /locations, PUT /locations/{id}, api, db, locations | — | — | not started | not run | 0 | No tests | 0/2 tested · 0/2 passing | — |
| US-009 | EPIC-003 | Assign an item to a storage location | US-009 | 3 | PUT /items/{id}, api, db, items, locations | — | — | not started | not run | 0 | No tests | 0/2 tested · 0/2 passing | — |
| US-010 | EPIC-004 | View the stock overview screen | US-010 | 4 | GET /stock/overview, api, items, locations, spa | — | — | not started | not run | 0 | No tests | 0/2 tested · 0/2 passing | — |
| US-011 | EPIC-004 | View on-hand stock by item | US-011 | 3 | GET /items/{id}, api, items, spa | — | — | not started | not run | 0 | No tests | 0/1 tested · 0/1 passing | — |
| US-012 | EPIC-004 | View stock by storage location | US-012 | 4 | GET /locations/{id}/items, api, items, locations, spa | — | — | not started | not run | 0 | No tests | 0/2 tested · 0/2 passing | — |
| US-013 | EPIC-005 | Scan a barcode to find an item | US-013, US-013-T1, US-013-T2, US-013-T3 | 5 | GET /items/lookup, api, items, spa | — | — | not started | not run | 0 | No tests | 0/3 tested · 0/3 passing | — |
| US-014 | EPIC-005 | Scan to update an item's stock count | US-014 | 5 | POST /items/{id}/adjustments, api, items, spa, stock_adjustments | — | — | not started | not run | 0 | No tests | 0/2 tested · 0/2 passing | — |
| US-015 | EPIC-006 | Adjust an item's on-hand count | US-015 | 4 | POST /items/{id}/adjustments, api, db, items, stock_adjustments | — | — | not started | not run | 0 | No tests | 0/2 tested · 0/2 passing | — |
| US-016 | EPIC-006 | Record who adjusted stock and when | US-016 | 4 | GET /items/{id}/adjustments, api, db, stock_adjustments | — | — | not started | not run | 0 | No tests | 0/2 tested · 0/2 passing | — |
<!-- sdlc:auto:end matrix -->
