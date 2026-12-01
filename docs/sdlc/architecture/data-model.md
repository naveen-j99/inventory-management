# Data Model

<!-- sdlc:auto:start entities -->
### users

| Field | Type | PK | FK | Nullable |
|---|---|---|---|---|
| id | uuid | True | — | False |
| email | citext | False | — | False |
| password_hash | text | False | — | True |
| role | varchar(20) | False | — | False |
| is_active | boolean | False | — | False |
| created_at | timestamptz | False | — | False |

### sessions

| Field | Type | PK | FK | Nullable |
|---|---|---|---|---|
| id | uuid | True | — | False |
| user_id | uuid | False | users.id | False |
| token_hash | text | False | — | False |
| expires_at | timestamptz | False | — | False |
| revoked_at | timestamptz | False | — | True |
| created_at | timestamptz | False | — | False |

### locations

| Field | Type | PK | FK | Nullable |
|---|---|---|---|---|
| id | uuid | True | — | False |
| identifier | varchar(64) | False | — | False |
| type | varchar(10) | False | — | False |
| created_at | timestamptz | False | — | False |

### items

| Field | Type | PK | FK | Nullable |
|---|---|---|---|---|
| id | uuid | True | — | False |
| sku | varchar(64) | False | — | False |
| description | text | False | — | False |
| barcode | varchar(128) | False | — | True |
| location_id | uuid | False | locations.id | True |
| on_hand_quantity | integer | False | — | False |
| created_at | timestamptz | False | — | False |
| updated_at | timestamptz | False | — | False |

### stock_adjustments

| Field | Type | PK | FK | Nullable |
|---|---|---|---|---|
| id | uuid | True | — | False |
| item_id | uuid | False | items.id | False |
| user_id | uuid | False | users.id | False |
| previous_quantity | integer | False | — | False |
| new_quantity | integer | False | — | False |
| created_at | timestamptz | False | — | False |
<!-- sdlc:auto:end entities -->

<!-- sdlc:auto:start relationships -->
| Source | Target | Type |
|---|---|---|
| users | sessions | one-to-many |
| users | stock_adjustments | one-to-many |
| locations | items | one-to-many |
| items | stock_adjustments | one-to-many |
<!-- sdlc:auto:end relationships -->

<!-- sdlc:auto:start er-diagram -->
```mermaid
erDiagram
  users {
    uuid id PK
    citext email
    text password_hash
    varchar_20_ role
    boolean is_active
    timestamptz created_at
  }
  sessions {
    uuid id PK
    uuid user_id FK
    text token_hash
    timestamptz expires_at
    timestamptz revoked_at
    timestamptz created_at
  }
  locations {
    uuid id PK
    varchar_64_ identifier
    varchar_10_ type
    timestamptz created_at
  }
  items {
    uuid id PK
    varchar_64_ sku
    text description
    varchar_128_ barcode
    uuid location_id FK
    integer on_hand_quantity
    timestamptz created_at
    timestamptz updated_at
  }
  stock_adjustments {
    uuid id PK
    uuid item_id FK
    uuid user_id FK
    integer previous_quantity
    integer new_quantity
    timestamptz created_at
  }
  users ||--o{ sessions : "one-to-many"
  users ||--o{ stock_adjustments : "one-to-many"
  locations ||--o{ items : "one-to-many"
  items ||--o{ stock_adjustments : "one-to-many"
```
<!-- sdlc:auto:end er-diagram -->
