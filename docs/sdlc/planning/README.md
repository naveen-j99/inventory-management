# Planning

> Maintained by QuorQ AI SDLC. Text between `sdlc:auto` markers is regenerated; anything outside them is yours and is kept.

<!-- sdlc:auto:start narrative -->
### EPIC-001 · approved · source: planning:EPIC-001

Email/password sign-in for a single warehouse's users with two roles (staff and manager/admin) enforced via role-based access control, with minimal manager-driven account management and no self-service registration.

Lightweight MVP scope assumption: managers add and deactivate the handful of users needing access; security outcomes are checkable -- passwords stored hashed, sessions expire, sign-out or deactivation ends the session.

**Related:** US-001, US-002, US-003, US-004

### EPIC-002 · approved · source: planning:EPIC-002

The item catalog is the backbone of the system: every SKU carries a description, optional barcode, storage location and on-hand quantity, maintained by managers/admins and sized for up to a few thousand SKUs.

Assumption: no spreadsheet import/export requested; data can be seeded via CSV if needed but bulk import/export is not part of this MVP.

**Related:** US-005, US-006, US-007

### EPIC-003 · approved · source: planning:EPIC-003

Storage location records (bin/shelf/zone) within the single warehouse, so every item can be tied to where it physically sits.

Assumption: a single warehouse site is in scope; multi-site support is not included.

**Related:** US-008, US-009

### EPIC-004 · approved · source: planning:EPIC-004

A real-time, accurate view of on-hand stock by item and by location, including a stock overview screen as the default landing view -- described as the non-negotiable core of the product.

Assumption: manager reporting beyond this on-hand overview (stock value, movement-history reports) is recognised but not part of this Lightweight MVP.

**Related:** US-010, US-011, US-012

### EPIC-005 · approved · source: planning:EPIC-005

Find and update an item by scanning its barcode with the device camera through the browser, with a manual entry fallback always available.

Assumption: no dedicated handheld scanner hardware and no native mobile app (explicitly out of scope).

**Related:** US-013, US-014

### EPIC-006 · approved · source: planning:EPIC-006

Users keep on-hand quantities accurate by directly adjusting an item's stock count; each adjustment immediately updates the real-time on-hand view and is attributed to the user and time.

Assumption: fuller stock movements (receiving/putaway, picking/shipping, reorder/low-stock alerts) are secondary and not part of this Lightweight MVP; direct count adjustment is the included mechanism for changing stock.

**Related:** US-015, US-016
<!-- sdlc:auto:end narrative -->
