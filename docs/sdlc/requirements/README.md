# Product Requirements

> Maintained by QuorQ AI SDLC. Text between `sdlc:auto` markers is regenerated; anything outside them is yours and is kept.

<!-- sdlc:auto:start narrative -->
## Summary

### REQ-TECH-001 · approved · source: requirements:technology-stack

Technology stack approved by the product owner for this lightweight MVP: FastAPI backend, React frontend, PostgreSQL database, hosted on AWS.

- Backend: FastAPI 0.115 -- chosen for straightforward API/permission work (stock movements, two roles), pairs cleanly with React and the camera-scanning flow; no ERP/accounting integrations needed.
- Frontend: React 19 -- one responsive app for staff on tablets/phones and managers on desktop, with mature camera barcode-reading libraries, no native app or handheld hardware; comfortable at a handful of concurrent users.
- Database: PostgreSQL 16 -- transactional safety for concurrent stock updates, handles catalog/locations/movement history, supports reports running directly off the same database, sufficient for a few thousand SKUs.
- Cloud: AWS -- standard hosting for the app, PostgreSQL and outbound email for a single internal tool with a few users, scales down to a small inexpensive footprint.

### REQ-SVC-001 · approved · source: requirements:services

One external runtime service is approved: an SMTP email server for reorder/low-stock alerts and account/password-reset emails.

- Email: SMTP server (saas), env vars SMTP_HOST, SMTP_PORT, SMTP_USER, SMTP_PASSWORD -- simplest fit for an internal tool's reorder/low-stock manager notifications and account/password-reset emails.
- API keys/secrets needed: SMTP_HOST, SMTP_PASSWORD, SMTP_PORT, SMTP_USER (values are configuration, not to be hardcoded; use placeholders such as <smtp-host>, <smtp-password> etc. when documenting setup).

### REQ-SCOPE-001 · approved · source: requirements:scope

Delivery scope is a lightweight MVP for a single warehouse: item catalog, locations, stock overview, manual and barcode-scan entry, direct count adjustment, and single-role-pair login -- explicitly excluding native/handheld scanner hardware.

In scope: item (SKU) catalog with quantity and storage location; real-time on-hand stock view by item and location; storage location (bin/shelf/zone) records; manual SKU and quantity entry; barcode scanning via device camera in the browser to find/update an item; direct stock count adjustment; stock overview screen; single-warehouse login with email and password sign-in.
Out of scope: native mobile app with dedicated handheld barcode-scanner hardware integration.
Requirements version: 1.

### REQ-FEAT-001 · approved · source: requirements:functional:sign-in-accounts

Sign-in and account management: email/password authentication, sign-out and session expiry, two roles with role-based access, and manager-controlled user accounts.

- Email and password sign-in: correct match on a registered, active account signs the user in and opens the stock overview; a wrong match shows one generic invalid-credentials message without revealing which field was wrong.
- Sign out and session expiry: a user can sign out to end their session; sessions also end after a configured inactivity period; after sign-out or expiry, sign-in is required again before any protected screen or action.
- Role-based access: two roles -- floor/warehouse staff and manager/admin. Staff can scan items, view stock and adjust stock counts. Managers can do all of that plus edit the item catalog, manage storage locations and manage user accounts.
- Manage user accounts: managers add and deactivate the handful of users needing access and assign each a role. New users are created with a placeholder credential such as <set-at-first-login> and can sign in once their password is set; deactivating a user stops future sign-in and ends any active session.

**Related:** NFR-001, NFR-002, NFR-003, NFR-004

### REQ-FEAT-002 · approved · source: requirements:functional:stock-overview

Stock overview screens show current on-hand quantities per item and per storage location, updating immediately after any count change.

- Stock overview screen: default landing screen listing each item with SKU, description, storage location and current on-hand quantity; reflects the latest value on view or refresh after a change.
- On-hand stock by item: open a single item to confirm its current on-hand quantity and assigned storage location.
- Stock by storage location: select a location to see the items and quantities held there; a location with no items is shown as empty, not as an error.

**Related:** NFR-005, NFR-006

### REQ-FEAT-003 · approved · source: requirements:functional:finding-items

Items can be found by scanning a barcode with the device camera, by typing a SKU manually, or by searching/browsing the catalog.

- Scan a barcode to find an item: scanning with the device camera in the browser opens the matching catalog item with its on-hand quantity and location; a barcode matching nothing reports no match and offers manual SKU entry; if the camera is unavailable or access is declined, manual entry is shown instead.
- Manual SKU and quantity entry: find an item by typing its SKU to see current location and on-hand quantity, then enter quantities by hand; a SKU matching nothing reports no match and changes nothing; entered quantities are validated as non-negative numbers before acceptance.
- Search and browse the catalog: search by part of a SKU, description or barcode and browse results, each showing location and on-hand quantity; the list is paged or scrollable and stays responsive for up to a few thousand SKUs.

**Related:** NFR-006, NFR-007, NFR-008

### REQ-FEAT-004 · approved · source: requirements:functional:stock-adjustments

Stock counts can be adjusted after finding an item by scan or manual entry, with validation on quantities and an attributable record of each change.

- Scan to update stock count: after finding an item by scanning its barcode, a user enters a new counted quantity to update on-hand stock; invalid quantities (negative or non-numeric) are rejected and the existing quantity is left unchanged; accepted changes are recorded with the user's identity and a timestamp.
- Adjust on-hand count: set an item's on-hand quantity to a corrected value (found by scan or manual entry); the stock overview updates immediately; negative or non-whole-number values where whole units are expected are rejected with a clear message and the previous quantity is retained.
- Record who adjusted stock: each confirmed adjustment stores the item, previous and new quantity, the user's identity and a timestamp; a manager/admin can view an item's recent adjustments with user and time for each change.

**Related:** NFR-005, NFR-006

### REQ-FEAT-005 · approved · source: requirements:functional:item-catalog

Managers create and edit catalog items, each with a unique SKU, description, optional barcode, storage location and starting on-hand quantity.

- Create and edit catalog items: managers create and edit items with a unique SKU, a description, an optional barcode and a storage location, each starting with an on-hand quantity. A duplicate SKU is rejected with a message that the SKU must be unique, and saved edits appear wherever the item is shown.

### REQ-FEAT-006 · approved · source: requirements:functional:storage-locations

Managers create and edit storage location records (bin/shelf/zone) and assign items to them within the single warehouse.

- Manage storage locations: managers create and edit storage location records identified as bin, shelf or zone, each with a unique identifier. A duplicate identifier is rejected with a message that the identifier must be unique; saved locations become selectable when assigning items.
- Assign item to a location: managers assign each item to an existing storage location so the on-hand view shows where it is kept; the location selector offers only locations that exist in the single warehouse.

### NFR-001 · approved · source: requirements:NFR-001

Security: account passwords are held only in hashed form and never stored or shown in readable plain text.

Quality requirement, not a story: passwords stored only as hashes.

### NFR-002 · approved · source: requirements:NFR-002

Security: sessions end on sign-out, after configured inactivity, and when a manager deactivates the account.

A signed-in session ends on sign-out, after the configured inactivity period, and on account deactivation; after any of these the user must sign in again, and a deactivated user cannot sign in at all.

### NFR-003 · approved · source: requirements:NFR-003

Security: every protected stock screen and action requires an active signed-in session, and manager-only actions are refused to staff with no data change.

Role checks are enforced on protected actions; manager-only actions attempted directly by floor staff are refused with no change to the data.

### NFR-004 · approved · source: requirements:NFR-004

Security: a failed sign-in shows one generic invalid-credentials message without revealing which field was wrong.

Generic sign-in failure message, not field-specific, to avoid revealing account enumeration information.

### NFR-005 · approved · source: requirements:NFR-005

Performance: confirmed stock count adjustments update the on-hand quantity immediately so overview and item views show the latest value.

Stock changes must be reflected immediately after a confirmed adjustment.

### NFR-006 · approved · source: requirements:NFR-006

Scalability: the system stays responsive and accurate for up to a few thousand SKUs and a handful of concurrent users in a single warehouse, including concurrent edits to the same item.

Target: up to a few thousand SKUs and a handful of concurrent users, single warehouse site; catalog lists paged or scrollable; accuracy maintained even when two staff update the same item at the same time.

### NFR-007 · approved · source: requirements:NFR-007

Compatibility: one responsive web app usable in supported browsers on tablets and phones (for scanning) and on desktop (for management), with no native app or dedicated scanner hardware.

Runs as a single responsive web app across supported device browsers.

### NFR-008 · approved · source: requirements:NFR-008

Usability: manual SKU/quantity entry is always available as a fallback when the device camera is unavailable or access is declined.

Ensures users can always find and update stock even without camera-based scanning.
<!-- sdlc:auto:end narrative -->

<!-- sdlc:auto:start summary -->
**Requirements version:** v1  
**Delivery scope:** lightweight  
**Approved:** 2026-12-01

**Capabilities in scope:** Item (SKU) catalog with quantity and storage location, Real-time on-hand stock view by item and location, Storage location (bin/shelf/zone) records, Manual SKU and quantity entry, Barcode scanning to find and update an item, Direct stock count adjustment, Stock overview screen, Single-user login, Email and password sign-in, Barcode scanning through the device camera in the browser

**Approved technology stack:**

| Layer | Choice | Rationale |
|---|---|---|
| backend | FastAPI | The system records stock movements (receive, adjust, pick/ship) and enforces two roles with role-based access, which is straightforward API and permission work. FastAPI is a good fit for that, keeps the server simple for your small scale, and pairs cleanly with the React front end and the camera-scanning flow. No external ERP/accounting integrations are needed, so a lean API server is all this requires. |
| cloud | AWS | You need standard, dependable web hosting for a single internal tool with a few users — no unusual infrastructure. AWS covers hosting the app, the PostgreSQL database and outbound email reliably in one place, and scales down to a small, inexpensive footprint appropriate for one warehouse. |
| database | PostgreSQL | Accurate real-time stock counts depend on reliable, consistent updates — when two staff touch the same item, the on-hand number must stay correct. PostgreSQL gives that transactional safety, handles the item catalog, locations and movement history cleanly, and is more than enough for a few thousand SKUs. It also lets reports (stock-on-hand, stock value, movement history) run directly off the same database. |
| frontend | React | Your staff work on tablets and phones on the warehouse floor and managers work on desktop, all in the browser. React gives one responsive app that serves both, and it has mature, well-supported libraries for reading barcodes through the device camera (the scanning approach you asked for) without any native app or handheld hardware. At a handful of concurrent users this is well within what a React app handles comfortably. |
<!-- sdlc:auto:end summary -->

<!-- sdlc:auto:start epics -->
## EPIC-001: Sign-in and Role-Based Access

Email/password sign-in for a single warehouse's users, with two roles — floor/warehouse staff and managers/admins — enforced through role-based access control. Scope assumption: this is a Lightweight MVP internal tool, so account management is kept minimal (a manager/admin can add and deactivate the handful of users who need access); there is no self-service registration, payment or billing. Security is stated as checkable outcomes: passwords are stored hashed, sessions expire, and signing out or deactivating an account ends the session.

### US-001: Sign in with email and password

**Priority:** critical

> As a warehouse user (staff or manager/admin), I want to sign in with my email address and password, so that only authorised people can view and change stock data.

| ID | Given | When | Then |
|---|---|---|---|
| AC-001 | I have a registered, active account | I enter my correct email and password and submit | I am signed in and taken to the stock overview screen |
| AC-002 | I am on the sign-in screen | I enter an email or password that does not match an active account | I am not signed in and I see a generic message that the credentials are invalid, without revealing which field was wrong |
| AC-003 | a user account exists | the account's password is stored | it is held only in hashed form and never in readable plain text |

### US-002: Sign out and session expiry

**Priority:** high

> As a signed-in user, I want my session to end when I sign out or after a period of inactivity, so that a shared tablet or desktop cannot be used by someone else under my identity.

| ID | Given | When | Then |
|---|---|---|---|
| AC-004 | I am signed in | I choose to sign out | my session ends and I must sign in again to access any stock screen |
| AC-005 | I am signed in and leave the app idle beyond the configured session lifetime | I next try to use a protected screen or action | my session has expired and I am required to sign in again |
| AC-006 | a manager/admin deactivates my account | I next try to use a protected screen or action | my session no longer grants access and I cannot sign in again |

### US-003: Role-based access to staff and manager actions

**Priority:** high

> As a manager/admin, I want staff and manager/admin roles to control who can do what, so that floor staff can update stock while catalog editing and oversight stay with managers.

| ID | Given | When | Then |
|---|---|---|---|
| AC-007 | I am signed in as floor/warehouse staff | I use the app | I can scan items, view stock and adjust stock counts, but I cannot create or edit catalog items, locations or user accounts |
| AC-008 | I am signed in as a manager/admin | I use the app | I can do everything floor staff can do and also edit the item catalog, manage storage locations and manage user accounts |
| AC-009 | I am signed in as floor/warehouse staff | I attempt a manager-only action directly | the action is refused and the data is not changed |

### US-004: Manage warehouse user accounts

**Priority:** medium

> As a manager/admin, I want to add and deactivate the small set of users who need access and assign each a role, so that only current staff can sign in and each has the right permissions.

| ID | Given | When | Then |
|---|---|---|---|
| AC-010 | I am a manager/admin on the user management screen | I create a user with an email address and a role of staff or manager/admin | the user is created with a placeholder credential such as <set-at-first-login> and can sign in once their password is set |
| AC-011 | an active user exists | I deactivate that user | the user can no longer sign in and any active session for them ends |
| AC-012 | this is the Lightweight MVP | I review account management | management is limited to add, assign role and deactivate for a single warehouse's handful of users, with no self-service registration (assumption carried from the confirmed understanding) |

## EPIC-002: Item (SKU) Catalog

The item catalog is the backbone of the system: every item (SKU) carries a description, an optional barcode, a storage location and an on-hand quantity. Managers/admins maintain the catalog; it is sized for a single warehouse of up to a few thousand SKUs. Assumption: no spreadsheet import/export was requested — data can be seeded via CSV if needed but bulk import/export is not part of this MVP.

### US-005: Create and edit catalog items

**Priority:** critical

> As a manager/admin, I want to create and edit items with a SKU, description, optional barcode and storage location, so that the catalog accurately reflects what the warehouse stocks.

| ID | Given | When | Then |
|---|---|---|---|
| AC-013 | I am a manager/admin on the new item form | I enter a unique SKU, a description, an optional barcode and a storage location and save | the item is created and appears in the catalog with a starting on-hand quantity |
| AC-014 | an item already uses a SKU | I try to save a new item with that same SKU | the save is rejected and I am told the SKU must be unique |
| AC-015 | an existing item | I edit its description, barcode or storage location and save | the changes are stored and shown wherever the item appears |

### US-006: Enter SKU and quantity manually

**Priority:** high

> As a warehouse user, I want to find an item by typing its SKU and enter a quantity manually, so that I can work even when a barcode is missing or the camera cannot scan.

| ID | Given | When | Then |
|---|---|---|---|
| AC-016 | an item with a known SKU exists | I type the SKU into the find/entry field | the matching item is shown with its current location and on-hand quantity |
| AC-017 | I have found an item manually | I enter a quantity value and confirm | the entered quantity is validated as a non-negative number before it is accepted |
| AC-018 | I type a SKU that no item uses | I submit it | I am told no item matches and no record is changed |

### US-007: Search and browse the catalog

**Priority:** medium

> As a warehouse user, I want to search and browse items by SKU, description or barcode, so that I can quickly locate the item I need to check or update.

| ID | Given | When | Then |
|---|---|---|---|
| AC-019 | items exist in the catalog | I search by part of a SKU, description or barcode | a list of matching items is shown, each with its location and on-hand quantity |
| AC-020 | the catalog holds up to a few thousand SKUs | I browse the catalog | the list is paged or scrollable and remains responsive for that volume |

## EPIC-003: Storage Locations

Storage location records (bin/shelf/zone) within the single warehouse, so that every item can be tied to where it physically sits. Assumption: a single warehouse site is in scope; multi-site support is not included.

### US-008: Manage storage location records

**Priority:** high

> As a manager/admin, I want to create and edit storage locations identified as bin, shelf or zone, so that items can be assigned to real, named places in the warehouse.

| ID | Given | When | Then |
|---|---|---|---|
| AC-021 | I am a manager/admin on the locations screen | I create a location with a unique identifier and type (bin, shelf or zone) | the location is saved and becomes selectable when assigning items |
| AC-022 | a location identifier is already in use | I try to save another location with the same identifier | the save is rejected and I am told the identifier must be unique |

### US-009: Assign an item to a storage location

**Priority:** high

> As a manager/admin, I want to assign each item to a storage location, so that the on-hand view shows where each item is kept.

| ID | Given | When | Then |
|---|---|---|---|
| AC-023 | an item and at least one location exist | I set the item's storage location to an existing location and save | the item shows that location everywhere its stock is displayed |
| AC-024 | I am editing an item's location | I open the location selector | only locations that exist in the single warehouse are available to choose |

## EPIC-004: Real-Time Stock Overview

A real-time, accurate view of on-hand stock by item and by location, including a stock overview screen as the default landing view. This is the non-negotiable core of the product. Assumption: manager reporting beyond this on-hand overview (such as stock value and movement-history reports) is recognised in the confirmed understanding but is not part of this Lightweight MVP.

### US-010: View the stock overview screen

**Priority:** critical

> As a warehouse user, I want a stock overview screen showing current on-hand quantities, so that I can see at a glance what stock exists across the warehouse.

| ID | Given | When | Then |
|---|---|---|---|
| AC-025 | items exist with on-hand quantities | I open the stock overview screen | I see each item with its SKU, description, storage location and current on-hand quantity |
| AC-026 | a stock count or adjustment has just changed an item's quantity | I view or refresh the overview | the quantity shown reflects the latest value |

### US-011: View on-hand stock by item

**Priority:** high

> As a warehouse user, I want to look up a single item's on-hand quantity and location, so that I can confirm how much of a specific SKU is held and where.

| ID | Given | When | Then |
|---|---|---|---|
| AC-027 | an item exists in the catalog | I open that item | I see its current on-hand quantity and the storage location it is assigned to |

### US-012: View stock by storage location

**Priority:** medium

> As a warehouse user, I want to see which items and quantities sit in a given storage location, so that I can check or audit the contents of a bin, shelf or zone.

| ID | Given | When | Then |
|---|---|---|---|
| AC-028 | items are assigned to storage locations | I select a location | I see the list of items assigned to it with their on-hand quantities |
| AC-029 | a location has no items assigned | I view it | it is shown as empty rather than showing an error |

## EPIC-005: Barcode Scanning

Find and update an item by scanning its barcode. Assumption: scanning uses the device camera through the browser on warehouse tablets/phones; there is no dedicated handheld scanner hardware and no native mobile app (that combination is explicitly out of scope). A manual entry fallback is always available.

### US-013: Scan a barcode to find an item

**Priority:** high

> As a warehouse user, I want to scan an item's barcode with my device camera to pull up the item, so that I can identify stock quickly without typing.

| ID | Given | When | Then |
|---|---|---|---|
| AC-030 | I am on a device with a camera in a supported browser | I start a scan and point the camera at a barcode that matches a catalog item | the matching item is opened showing its current on-hand quantity and storage location |
| AC-031 | I scan a barcode that matches no catalog item | the scan is read | I am told no item matches and I am offered the manual SKU entry option |
| AC-032 | the camera is unavailable or I decline camera access | I open the scan screen | I am shown the manual SKU/quantity entry option instead so I can still work |

### US-014: Scan to update an item's stock count

**Priority:** high

> As a warehouse user, I want to scan an item and then update its stock count, so that I can correct on-hand quantities at the shelf.

| ID | Given | When | Then |
|---|---|---|---|
| AC-033 | I have found an item by scanning its barcode | I enter a new counted quantity and confirm | the item's on-hand quantity is updated to the entered value and the change is recorded with my identity and a timestamp |
| AC-034 | I have scanned an item | I enter an invalid quantity such as a negative or non-numeric value | the update is rejected and the existing quantity is left unchanged |

## EPIC-006: Direct Stock Count Adjustment

Users keep on-hand quantities accurate by directly adjusting an item's stock count. Each adjustment immediately updates the real-time on-hand view and is attributed to the user and time. Assumption: fuller stock movements — receiving/putaway, picking/shipping and reorder/low-stock alerts — are supporting features in the confirmed understanding but are secondary and not part of this Lightweight MVP; direct count adjustment is the included mechanism for changing stock.

### US-015: Adjust an item's on-hand count

**Priority:** critical

> As a warehouse user, I want to set an item's on-hand quantity to a corrected value, so that the recorded stock matches what is physically present.

| ID | Given | When | Then |
|---|---|---|---|
| AC-035 | I have found an item by scan or manual entry | I enter a corrected on-hand quantity and confirm | the item's on-hand quantity is updated to that value immediately in the stock overview |
| AC-036 | I am adjusting a count | I enter a value that is negative or not a whole number where whole units are expected | the adjustment is rejected with a clear message and the previous quantity is retained |

### US-016: Record who adjusted stock and when

**Priority:** medium

> As a manager/admin, I want each stock adjustment to capture who made it and when, so that there is basic accountability for changes to on-hand figures.

| ID | Given | When | Then |
|---|---|---|---|
| AC-037 | a user confirms a stock count adjustment | the quantity is updated | the system stores the item, the previous and new quantity, the user's identity and a timestamp |
| AC-038 | an adjustment has been recorded | a manager/admin views that item's recent adjustments | they can see the user and time for the change |
<!-- sdlc:auto:end epics -->
