# Planning

> Maintained by QuorQ AI SDLC. Text between `sdlc:auto` markers is regenerated; anything outside them is yours and is kept.

<!-- sdlc:auto:start narrative -->
### EPIC-001 · approved · source: planning:EPIC-001

Email/password sign-in for a single warehouse's users with two roles (floor/warehouse staff and managers/admins) enforced via role-based access control. Scoped as a lightweight MVP: minimal account management (manager/admin adds/deactivates users), no self-service registration, payment or billing.

Goal: deliver sign-in, session lifecycle and role enforcement as a lightweight internal-tool feature set. Security outcomes are stated as checkable: passwords stored hashed, sessions expire on inactivity, and sign-out or deactivation ends the session immediately. Covers stories US-001 (sign in), US-002 (sign out/session expiry), US-003 (role-based access), and US-004 (manage user accounts).

**Related:** US-001, US-002, US-003, US-004

### EPIC-002 · approved · source: planning:EPIC-002

The item (SKU) catalog is the system's backbone: every item carries a description, optional barcode, storage location and on-hand quantity. Managers/admins maintain it; sized for a single warehouse of up to a few thousand SKUs.

Goal: let managers create/edit catalog items and let all warehouse users find items manually and search/browse the catalog. Assumption: no spreadsheet import/export requested for this MVP — CSV seeding only, no bulk import/export. Covers stories US-005 (create/edit items), US-006 (manual SKU/quantity entry), US-007 (search and browse).

**Related:** US-005, US-006, US-007

### EPIC-003 · approved · source: planning:EPIC-003

Storage location records (bin/shelf/zone) within the single warehouse so every item can be tied to where it physically sits.

Goal: provide manager-maintained location records and item-to-location assignment. Assumption: single warehouse site in scope; multi-site support not included. Covers stories US-008 (manage location records) and US-009 (assign item to location).

**Related:** US-008, US-009

### EPIC-004 · approved · source: planning:EPIC-004

A real-time, accurate view of on-hand stock by item and by location, including a stock overview screen as the default landing view — described as the non-negotiable core of the product.

Goal: deliver the stock overview, per-item view, and per-location view. Assumption: manager reporting beyond this on-hand overview (stock value, movement-history reports) is recognised as a need but is not part of this lightweight MVP. Covers stories US-010 (stock overview screen), US-011 (view by item), US-012 (view by location).

**Related:** US-010, US-011, US-012

### EPIC-005 · approved · source: planning:EPIC-005

Find and update an item by scanning its barcode using the device camera through the browser, with manual entry always available as a fallback.

Goal: add camera-based barcode scanning for lookup and for stock-count updates at the shelf. Assumption: browser-based camera scanning on tablets/phones only — no dedicated handheld scanner hardware and no native mobile app; that combination is explicitly out of scope. Covers stories US-013 (scan to find item) and US-014 (scan to update stock count).

**Related:** US-013, US-014

### EPIC-006 · approved · source: planning:EPIC-006

Users keep on-hand quantities accurate by directly adjusting an item's stock count; each adjustment immediately updates the real-time on-hand view and is attributed to the user and time.

Goal: deliver direct count adjustment as the included mechanism for changing stock, with accountability (who/when) captured per adjustment. Assumption: fuller stock movements — receiving/putaway, picking/shipping, reorder/low-stock alerts — are recognised as supporting features but are secondary and not part of this lightweight MVP. Covers stories US-015 (adjust on-hand count) and US-016 (record who/when).

**Related:** US-015, US-016

### SPRINT-1 · approved · source: planning:Sprint 1

First sprint of the approved plan (v1): stand up email/password sign-in, session lifecycle, and role-based access control.

Capacity: 20 points. Goal: Stand up email/password sign-in, session lifecycle, and role-based access control. Stories assigned: US-001 (8 pts, backend-agent), US-002 (3 pts, backend-agent), US-003 (5 pts, backend-agent) — total 16 of 20 points.

**Related:** US-001, US-002, US-003, EPIC-001

### SPRINT-2 · approved · source: planning:Sprint 2

Second sprint of the approved plan (v1): deliver manager user administration and storage location management.

Capacity: 20 points. Goal: Deliver manager user administration and storage location management. Stories assigned: US-004 (8 pts, backend-agent), US-008 (5 pts, backend-agent) — total 13 of 20 points.

**Related:** US-004, US-008, EPIC-001, EPIC-003

### SPRINT-3 · approved · source: planning:Sprint 3

Third sprint of the approved plan (v1): build the item catalog with manual entry, search/browse, and location assignment.

Capacity: 20 points. Goal: Build the item catalog with manual entry, search/browse, and location assignment. Stories assigned: US-005 (8 pts, backend-agent), US-006 (3 pts, frontend-agent), US-007 (5 pts, frontend-agent), US-009 (2 pts, backend-agent) — total 18 of 20 points.

**Related:** US-005, US-006, US-007, US-009, EPIC-002, EPIC-003

### SPRINT-4 · approved · source: planning:Sprint 4

Fourth sprint of the approved plan (v1): deliver the real-time stock overview, by-location view, and attributed stock adjustments.

Capacity: 20 points. Goal: Deliver the real-time stock overview, by-location view, and attributed stock adjustments. Stories assigned: US-010 (5 pts, frontend-agent), US-011 (2 pts, frontend-agent), US-012 (3 pts, frontend-agent), US-015 (5 pts, backend-agent), US-016 (3 pts, backend-agent) — total 18 of 20 points.

**Related:** US-010, US-011, US-012, US-015, US-016, EPIC-004, EPIC-006

### SPRINT-5 · approved · source: planning:Sprint 5

Fifth sprint of the approved plan (v1): add camera barcode scanning to find and update items at the shelf.

Capacity: 20 points. Goal: Add camera barcode scanning to find and update items at the shelf. Stories assigned: US-013 (8 pts, frontend-agent), US-014 (5 pts, frontend-agent) — total 13 of 20 points.

**Related:** US-013, US-014, EPIC-005
<!-- sdlc:auto:end narrative -->
