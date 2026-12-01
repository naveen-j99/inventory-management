# Architecture

> Maintained by QuorQ AI SDLC. Text between `sdlc:auto` markers is regenerated; anything outside them is yours and is kept.

<!-- sdlc:auto:start narrative -->
## Overview

### ARCH-001 · approved · source: architecture:summary

Overall architecture for a lightweight, single-warehouse inventory-management web app, approved as version 1.

Scope: MVP covering catalog, locations, real-time on-hand overview, manual and scan-based lookup, and direct stock-count adjustment. Built on the approved stack: React 19 responsive SPA (tablets, phones, desktop) with in-browser camera barcode scanning; FastAPI 0.115 API enforcing two roles (staff, manager/admin) via opaque server-side session tokens; PostgreSQL 16 holding catalog, locations, on-hand quantities and an adjustment audit trail with transactional consistency. SPA and API are served from two separate AWS origins; browser sends Authorization: Bearer token on every call. Outbound email for password-reset flows goes through the approved SMTP server.

### ARCH-002 · approved · source: architecture:technology-decisions

Approved technology stack: React 19 frontend, FastAPI 0.115 backend, PostgreSQL 16 database, AWS cloud.

Frontend: React 19 (alternatives considered: Vue, Svelte) -- one responsive SPA serves warehouse tablets, phones and manager desktops, using mature in-browser camera barcode libraries so no native app or handheld hardware is needed; reads API base URL from VITE_API_BASE_URL and sends session token as Bearer header. Backend: FastAPI 0.115 (alternatives: Django REST Framework, Flask) -- workload is CRUD plus role-based access and transactional stock adjustments; FastAPI keeps the server lean and pairs cleanly with the SPA and scanning flow. Database: PostgreSQL 16 (alternatives: MySQL, SQLite) -- transactional safety with row-level locking keeps on-hand counts correct under concurrent edits; single database holds catalog, locations, movement audit, and powers on-hand views for a few thousand SKUs; catalog search runs directly in PostgreSQL with no separate search service. Cloud: AWS (alternatives: Azure, GCP) -- hosts the static SPA (S3 + CloudFront), the API, managed PostgreSQL (RDS) and outbound email in one region, scaling down to a small, inexpensive footprint for one warehouse.

### ARCH-003 · approved · source: architecture:components

Four architectural components: the SPA, the API, the database, and the outbound email sender.

spa - Warehouse Web App (React 19): responsive single-page UI for sign-in, stock overview, item/location lookup, manual entry, in-browser camera barcode scanning and stock-count adjustment; stores the opaque session token and sends it as a Bearer header on every API call. api - Inventory API (FastAPI 0.115): REST API handling authentication and opaque session management, role-based access checks, item catalog and location CRUD, on-hand views, barcode/SKU lookup, and transactional stock-count adjustments with audit records. db - Inventory Database (PostgreSQL 16): durable, transactional store for users, sessions, locations, items, on-hand quantities and stock-adjustment history; row-level locking keeps on-hand counts accurate under concurrent updates. email - SMTP Email Sender (external SMTP server via SMTP_HOST/PORT/USER/PASSWORD): sends outbound email (password-set / password-reset messages) via the approved external SMTP server.

### ARCH-004 · approved · source: architecture:critical-paths:sign-in

Critical path for email/password sign-in using an opaque session token.

User submits email and password; API verifies against an active account, creates an opaque session token with an expiry, and returns it in the response body. A wrong email OR password yields a single generic invalid-credentials message (no distinction between the two, to avoid leaking which was wrong). The SPA stores the token and routes to the stock overview screen.

### ARCH-005 · approved · source: architecture:critical-paths:authenticated-request

Critical path for every authenticated, role-checked API call.

Every protected call carries an Authorization: Bearer header. The API validates the session (exists, not revoked, not expired, account active) and enforces the caller's role before acting. Manager-only actions attempted by staff are refused with no data change made.

### ARCH-006 · approved · source: architecture:critical-paths:lookup-and-adjust

Critical path for finding an item via scan or manual entry and correcting its on-hand quantity.

User finds an item by scanning its barcode in the browser or typing a SKU, enters a corrected on-hand quantity, and confirms. The API validates the quantity is a non-negative whole number, updates the item row inside a transaction with a row lock, and writes an adjustment record capturing user, timestamp, and previous/new quantity, so the stock overview reflects the latest value immediately.

### ARCH-007 · approved · source: architecture:entities

Data model: five tables covering users, sessions, locations, items, and the stock-adjustment audit trail.

users: id, email, password_hash, role, is_active, created_at. sessions: id, user_id, token_hash, expires_at, revoked_at, created_at. locations: id, identifier, type, created_at. items: id, sku, description, barcode, location_id, on_hand_quantity, created_at, updated_at. stock_adjustments: id, item_id, user_id, previous_quantity, new_quantity, created_at.

### ARCH-008 · approved · source: architecture:endpoints:auth-and-users

Authentication, session, and user-management endpoints.

POST /auth/login - sign in with email and password; returns an opaque session token on success, or one generic invalid-credentials error. POST /auth/logout - revoke the current session. GET /auth/me - return the signed-in user's identity and role. POST /users - create a user with email and role, password starts as placeholder <set-at-first-login>; manager/admin only. GET /users - list warehouse users; manager/admin only. POST /users/{id}/deactivate - deactivate a user and revoke their active sessions; manager/admin only. POST /users/{id}/set-password - set or reset a user's hashed password; used for first-login and password reset.

### ARCH-009 · approved · source: architecture:endpoints:locations-items-stock

Location, catalog, lookup, adjustment, and stock-overview endpoints.

GET /locations - list storage locations for selection/browsing. POST /locations - create a storage location with unique identifier; manager/admin only. PUT /locations/{id} - edit a storage location; manager/admin only. GET /locations/{id}/items - list items and on-hand quantities in a location; returns empty list (not an error) when none. GET /items - search/browse catalog by partial SKU, description or barcode; paged, each with location and on-hand quantity. POST /items - create a catalog item with unique SKU, description, optional barcode and location; rejects duplicate SKU; manager/admin only. GET /items/{id} - get a single item with current on-hand quantity and location. PUT /items/{id} - edit an item's description, barcode, or location; manager/admin only. GET /items/lookup - find an item by exact barcode or SKU; 404 with no-match signal when none, offering manual entry. POST /items/{id}/adjustments - set an item's on-hand quantity to a corrected value, validated, transactional, recorded; staff and manager/admin. GET /items/{id}/adjustments - view an item's recent stock adjustments with user and timestamp; manager/admin only. GET /stock/overview - paged stock-overview landing data: SKU, description, location, current on-hand quantity per item.

### ARCH-010 · approved · source: architecture:deployment-nodes

AWS deployment topology: static SPA hosting, API compute, managed database, and external email.

Web App (SPA origin): Amazon S3 + CloudFront serving the static React 19 build. Inventory API (API origin): AWS App Runner (or ECS Fargate) running FastAPI 0.115 on Python 3.12 via Uvicorn. Database: Amazon RDS for PostgreSQL 16. Email: external SMTP server, reached over SMTP with TLS.
<!-- sdlc:auto:end narrative -->

<!-- sdlc:auto:start building-blocks -->
## Building Block View

| ID | Name | Technology | Responsibility | Depends on |
|---|---|---|---|---|
| spa | Warehouse Web App | React 19 | Responsive single-page UI for sign-in, stock overview, item/location lookup, manual entry, in-browser camera barcode scanning and stock-count adjustment. Stores the opaque session token and sends it as a Bearer header on every API call. | api |
| api | Inventory API | FastAPI 0.115 | REST API: authentication and opaque session management, role-based access checks, item catalog and location CRUD, on-hand views, barcode/SKU lookup, and transactional stock-count adjustments with audit records. | db, email |
| db | Inventory Database | PostgreSQL 16 | Durable, transactional store for users, sessions, locations, items, on-hand quantities and the stock-adjustment history. Row-level locking keeps on-hand counts accurate under concurrent updates. | — |
| email | SMTP Email Sender | SMTP server (external, via SMTP_HOST/PORT/USER/PASSWORD) | Sends outbound email (password-set / password-reset messages) via the approved external SMTP server. | — |

```mermaid
graph TD
  c_spa["Warehouse Web App"]
  c_api["Inventory API"]
  c_db["Inventory Database"]
  c_email["SMTP Email Sender"]
  c_spa --> c_api
  c_api --> c_db
  c_api --> c_email
```
<!-- sdlc:auto:end building-blocks -->

<!-- sdlc:auto:start runtime -->
## Runtime View

### Email/password sign-in with opaque session

User submits email and password; API verifies against an active account, creates an opaque session token with an expiry, and returns it in the body. A wrong email OR password yields one generic invalid-credentials message. The SPA stores the token and routes to the stock overview.

- **Components:** spa, api, db
- **Modules:** auth_router, auth_service, session_repository, security
- **Key functions:** login(email, password), verify_password(plain, hash), create_session(user_id), generic_invalid_credentials()

```mermaid
sequenceDiagram
  participant U as Browser SPA
  participant A as Inventory API
  participant D as PostgreSQL
  U->>A: POST /auth/login email and password
  A->>D: SELECT active user by email
  D-->>A: user row or none
  A->>A: verify password hash
  alt invalid or inactive
    A-->>U: 401 generic invalid credentials
  else valid
    A->>D: INSERT session token with expiry
    A-->>U: 200 token in body
    U->>U: store token and open stock overview
  end
```

### Authenticated role-checked request

Every protected call carries Authorization: Bearer. The API validates the session (exists, not revoked, not expired, account active) and enforces the role before acting. Manager-only actions by staff are refused with no data change.

- **Components:** spa, api, db
- **Modules:** auth_dependency, rbac, session_repository
- **Key functions:** get_current_user(token), require_role(role), is_session_valid(session)

```mermaid
sequenceDiagram
  participant U as Browser SPA
  participant A as Inventory API
  participant D as PostgreSQL
  U->>A: Request with Authorization Bearer token
  A->>D: Load session and user
  D-->>A: session and user
  A->>A: check not expired not revoked and active
  A->>A: check role for the action
  alt not permitted
    A-->>U: 403 action refused no change
  else permitted
    A->>D: perform operation
    A-->>U: 200 result
  end
```

### Scan or manual lookup then adjust on-hand count

User finds an item by scanning its barcode in the browser or typing a SKU, enters a corrected on-hand quantity, and confirms. The API validates the quantity (non-negative whole number), updates the row under a transaction with row lock, and writes an adjustment record capturing user, timestamp and previous/new quantity, so the overview reflects the latest value immediately.

- **Components:** spa, api, db
- **Modules:** items_router, adjustment_service, item_repository, adjustment_repository
- **Key functions:** find_by_barcode(code), find_by_sku(sku), validate_quantity(value), adjust_on_hand(item_id, new_qty, user_id)

```mermaid
sequenceDiagram
  participant U as Browser SPA
  participant A as Inventory API
  participant D as PostgreSQL
  U->>U: scan barcode via camera or type SKU
  U->>A: GET item by barcode or sku
  A->>D: SELECT item
  D-->>A: item or none
  alt no match
    A-->>U: 404 offer manual entry
  else found
    A-->>U: item with on-hand and location
    U->>A: POST adjustment with new quantity
    A->>A: validate non-negative whole number
    alt invalid
      A-->>U: 400 rejected quantity unchanged
    else valid
      A->>D: BEGIN lock row update qty insert adjustment COMMIT
      A-->>U: 200 updated on-hand
    end
  end
```
<!-- sdlc:auto:end runtime -->

<!-- sdlc:auto:start deployment-view -->
## Deployment View

| Name | Service | Runtime | Scaling | Environment |
|---|---|---|---|---|
| Web App (SPA origin) | Amazon S3 + CloudFront | Static React 19 build | CDN edge cache, static | dev |
| Inventory API (API origin) | AWS App Runner (or ECS Fargate) | FastAPI 0.115 on Python 3.12 (Uvicorn) | 1 small instance, scale to 2 on demand for a handful of users | dev |
| Database | Amazon RDS for PostgreSQL 16 | PostgreSQL 16 | Single small instance with automated backups | dev |
| Email | External SMTP server | SMTP over TLS | External managed service | dev |

| Source | Target | Protocol |
|---|---|---|
| Web App (SPA origin) | Inventory API (API origin) | HTTPS (Authorization: Bearer) |
| Inventory API (API origin) | Database | PostgreSQL/TLS |
| Inventory API (API origin) | Email | SMTP/TLS |

```mermaid
graph LR
  n_Web_App__SPA_origin_["Web App (SPA origin)<br/>Amazon S3 + CloudFront"]
  n_Inventory_API__API_origin_["Inventory API (API origin)<br/>AWS App Runner (or ECS Fargate)"]
  n_Database["Database<br/>Amazon RDS for PostgreSQL 16"]
  n_Email["Email<br/>External SMTP server"]
  n_Web_App__SPA_origin_ -->|"HTTPS (Authorization: Bearer)"| n_Inventory_API__API_origin_
  n_Inventory_API__API_origin_ -->|"PostgreSQL/TLS"| n_Database
  n_Inventory_API__API_origin_ -->|"SMTP/TLS"| n_Email
```
<!-- sdlc:auto:end deployment-view -->

<!-- sdlc:auto:start decisions -->
## Architecture Decisions

| Layer | Choice | ADR |
|---|---|---|
| Frontend | React 19 | [ADR-0001](adr/frontend.md) |
| Backend | FastAPI 0.115 | [ADR-0002](adr/backend.md) |
| Database | PostgreSQL 16 | [ADR-0003](adr/database.md) |
| Cloud | AWS | [ADR-0004](adr/cloud.md) |
<!-- sdlc:auto:end decisions -->

<!-- sdlc:auto:start links -->
## Related Documents

- [Data Model](data-model.md)
- [API Specification](api/openapi.yaml)
- [Architecture Decision Records](adr/README.md)
<!-- sdlc:auto:end links -->
