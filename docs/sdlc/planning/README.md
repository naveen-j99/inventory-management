# Planning

> Maintained by QuorQ AI SDLC. Text between `sdlc:auto` markers is regenerated; anything outside them is yours and is kept.

<!-- sdlc:auto:start narrative -->
### EPIC-001 · approved · source: planning:EPIC-001

Email/password sign-in for a single warehouse's users with two roles (floor/warehouse staff and managers/admins) enforced via role-based access control.

Lightweight MVP scope: account management is minimal — a manager/admin can add and deactivate the handful of users who need access; no self-service registration, payment or billing. Security outcomes required: passwords stored hashed, sessions expire, and sign-out or deactivation ends the session.

**Related:** US-001, US-002, US-003, US-004

### EPIC-002 · approved · source: planning:EPIC-002

Item (SKU) catalog is the system's backbone: every item carries a description, optional barcode, storage location and on-hand quantity, sized for a single warehouse of up to a few thousand SKUs.

Managers/admins maintain the catalog. Assumption: no spreadsheet import/export requested — data can be seeded via CSV if needed but bulk import/export is not part of this MVP.

**Related:** US-005, US-006, US-007

### EPIC-003 · approved · source: planning:EPIC-003

Storage location records (bin/shelf/zone) within the single warehouse so every item can be tied to a physical location.

Assumption: a single warehouse site is in scope; multi-site support is not included.

**Related:** US-008, US-009

### EPIC-004 · approved · source: planning:EPIC-004

A real-time, accurate view of on-hand stock by item and by location, with the stock overview screen as the default landing view. Stated as the non-negotiable core of the product.

Assumption: manager reporting beyond this on-hand overview (e.g., stock value and movement-history reports) is recognised in the confirmed understanding but is not part of this Lightweight MVP.

**Related:** US-010, US-011, US-012

### EPIC-005 · approved · source: planning:EPIC-005

Find and update an item by scanning its barcode with the device camera through the browser, with a manual entry fallback always available.

Assumption: scanning uses the device camera through the browser on warehouse tablets/phones; there is no dedicated handheld scanner hardware and no native mobile app (explicitly out of scope).

**Related:** US-013, US-014

### EPIC-006 · approved · source: planning:EPIC-006

Users keep on-hand quantities accurate by directly adjusting an item's stock count, with each adjustment immediately reflected in the real-time overview and attributed to the user and time.

Assumption: fuller stock movements (receiving/putaway, picking/shipping, reorder/low-stock alerts) are recognised as supporting features but are secondary and not part of this Lightweight MVP; direct count adjustment is the included mechanism for changing stock.

**Related:** US-015, US-016

### SPRINT-1 · approved · source: planning:Sprint 1

Sprint 1 goal: stand up sign-in, session handling and role-based access control. Capacity: 20 points.

Plan version 1, approved. Goal: Stand up sign-in, session handling and role-based access control.

**Related:** US-001, US-002, US-003

### SPRINT-2 · approved · source: planning:Sprint 2

Sprint 2 goal: manager user administration and storage location records. Capacity: 20 points.

Plan version 1, approved. Goal: Manager user administration and storage location records.

**Related:** US-004, US-008, US-009

### SPRINT-3 · approved · source: planning:Sprint 3

Sprint 3 goal: item catalog — create/edit, manual entry, search and location assignment. Capacity: 20 points.

Plan version 1, approved. Goal: Item catalog: create/edit, manual entry, search and location assignment.

**Related:** US-005, US-006, US-007

### SPRINT-4 · approved · source: planning:Sprint 4

Sprint 4 goal: real-time stock overview and direct stock-count adjustments with audit trail. Capacity: 20 points.

Plan version 1, approved. Goal: Real-time stock overview and direct stock-count adjustments with audit trail.

**Related:** US-010, US-011, US-012, US-015, US-016

### SPRINT-5 · approved · source: planning:Sprint 5

Sprint 5 goal: camera barcode scanning to find and update stock. Capacity: 20 points.

Plan version 1, approved. Goal: Camera barcode scanning to find and update stock.

**Related:** US-013, US-014
<!-- sdlc:auto:end narrative -->
