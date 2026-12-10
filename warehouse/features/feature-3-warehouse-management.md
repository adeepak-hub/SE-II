# Feature: Warehouse Management

**Feature ID:** 3
**Branch pattern:** `feature/3-warehouse-management`
**Status:** Ready
**Created:** 2026-12-09
**Author:** Amith Deepak
**Input:** Office users add, update, and delete warehouses and define each warehouse's storage locations (pick slots and reserve bins) and dock doors.
**Depends on:** [Feature 1](feature-1-user-auth-access-control.md), [Feature 2](feature-2-company-management.md)
**Related:** [ADR-0003 MySQL](../docs/adr/0003-mysql-relational-database.md) · Screens: [warehouse-list.png](../docs/ui/feature-3/warehouse-list.png), [warehouse-edit.png](../docs/ui/feature-3/warehouse-edit.png), [locations.png](../docs/ui/feature-3/locations.png)

---

## User Stories

### US-3.1: Add warehouse
**As an** inventory clerk **I want to** add a warehouse with its code, name, and address **so that** stock and orders can be tracked by building.
**Priority:** P1

### US-3.2: Update warehouse
**As an** inventory clerk **I want to** change a warehouse's name, address, or phone **so that** records stay correct.
**Priority:** P2

### US-3.3: Delete warehouse
**As the** manager **I want to** delete a warehouse that was entered by mistake **so that** it does not appear in lists.
**Priority:** P3

### US-3.4: Define slots and bins
**As an** inventory clerk **I want to** create storage locations by aisle, side, section, and level **so that** workers are directed to exact places for put-away, picking, and counting.
**Priority:** P1

### US-3.5: Define dock doors
**As an** inventory clerk **I want to** list the receiving and shipping doors **so that** supplier orders and routes can be assigned a door.
**Priority:** P2

---

## Functional Requirements

- **FR-001**: A warehouse MUST have a unique `code` (2–10 letters/digits), `name`, `address1`, `city`, `state`, `zip`, `phone`.
- **FR-002**: `MANAGER` and `INVENTORY_CLERK` MAY add and update warehouses; only `MANAGER` MAY delete.
- **FR-003**: A warehouse MUST NOT be deleted if it has any locations with stock, employees, routes, or orders; the user MUST deactivate it instead (`isActive = false`).
- **FR-004**: A location code MUST follow `Aisle-Side-Section-Level` (e.g. `C-N-15-1`): aisle A–Z, side `N` or `S`, section 1–99, level 1–9.
- **FR-005**: Level `1` locations are **pick slots** (`PICK`); levels 2+ are **reserve bins** (`RESERVE`), unless the user overrides the type.
- **FR-006**: Location codes MUST be unique within a warehouse.
- **FR-007**: The user MAY generate a range of locations at once (aisle, side, section from–to, level from–to); existing codes in the range are skipped and reported.
- **FR-008**: A location MAY store a `capacityCases` (default 40) used by put-away (Feature 11).
- **FR-009**: A location with stock MUST NOT be deleted; it MAY be deactivated so no new stock is directed to it.
- **FR-010**: A dock door MUST have a number unique within the warehouse and a type `RECEIVING` or `SHIPPING`.

## Assumptions

- The sample inventory sheet's **Slot** column (`C-N-15-1`) is a pick slot and the **Bin** column (`C-N-15-2`) is a reserve bin.
- One location holds one item at a time (no mixed bins) — see Feature 11.
- Warehouse floor layout drawings are not stored in the system.

## Edge Cases

- Duplicate warehouse code (any letter case) → `409` `"Warehouse code already exists."`
- Location code `C-E-15-1` (bad side) → `400` `"Location code must look like C-N-15-1."`
- Generating 2,000+ locations in one request → `400` `"Generate at most 500 locations at a time."`
- Deleting a warehouse that has stock → `409` with the reason, offer **Deactivate**.
- Deactivating a location that is an item's assigned pick slot → `409` until the item is moved (Feature 4).

## Success Criteria

- **SC-001**: A clerk can create a full aisle (2 sides × 20 sections × 4 levels = 160 locations) in one action under 30 seconds.
- **SC-002**: No two active locations in a warehouse share a code (enforced by a DB unique index).
- **SC-003**: Every Gherkin scenario has at least one automated test.

---

## Key Entities

- **Warehouse**: a building with an address that holds stock, doors, employees, and routes.
- **Location**: one storage place (pick slot or reserve bin) identified by aisle-side-section-level.
- **Door**: a dock door used for receiving supplier orders or shipping to stores.

## Initial Data Model

### `warehouses`
| Field | Type | Rules |
|---|---|---|
| `id` | INTEGER PK | Auto-increment |
| `code` | VARCHAR(10) | Required, unique, uppercase |
| `name` | VARCHAR(100) | Required |
| `address1`, `city`, `state`, `zip`, `phone` | VARCHAR | Required (same rules as company) |
| `companyId` | INTEGER FK | → `companies.id` |
| `isActive` | BOOLEAN | Default `true` |

### `locations`
| Field | Type | Rules |
|---|---|---|
| `id` | INTEGER PK | Auto-increment |
| `warehouseId` | INTEGER FK | → `warehouses.id` |
| `aisle` | CHAR(1) | A–Z |
| `side` | CHAR(1) | `N` or `S` |
| `section` | TINYINT | 1–99 |
| `level` | TINYINT | 1–9 |
| `code` | VARCHAR(12) | Built from the parts; unique per warehouse |
| `type` | ENUM | `PICK`, `RESERVE` |
| `capacityCases` | INTEGER | Default 40 |
| `walkSequence` | INTEGER | Order used to direct put-away/pick paths |
| `isActive` | BOOLEAN | Default `true` |

### `doors`
| Field | Type | Rules |
|---|---|---|
| `id` | INTEGER PK | |
| `warehouseId` | INTEGER FK | → `warehouses.id` |
| `doorNumber` | VARCHAR(5) | Unique per warehouse |
| `type` | ENUM | `RECEIVING`, `SHIPPING` |

**Associations:** `Warehouse hasMany Location`, `Warehouse hasMany Door`, `Location belongsTo Warehouse`.

---

## Acceptance Criteria (Gherkin)

### US-3.1 — Add warehouse
#### Scenario: Clerk adds a warehouse
*   **Given** I am signed in as an `INVENTORY_CLERK`
*   **When** I add warehouse code `OKC1`, name `Oklahoma City DC`, and a full address
*   **Then** the API returns `201` and `OKC1` appears in the warehouse list

#### Scenario: Clerk adds a warehouse with a duplicate code
*   **Given** warehouse `OKC1` exists
*   **When** I add another warehouse with code `okc1`
*   **Then** the API returns `409` with `{ "message": "Warehouse code already exists." }`

### US-3.2 — Update warehouse
#### Scenario: Clerk updates the warehouse phone
*   **Given** warehouse `OKC1` exists
*   **When** I change its phone to `405-555-0199` and click **Save**
*   **Then** the API returns `200` and the list shows the new phone

### US-3.3 — Delete warehouse
#### Scenario: Manager deletes an empty warehouse
*   **Given** warehouse `TEST` has no locations, employees, routes, or orders
*   **When** I delete it and confirm
*   **Then** the API returns `204` and `TEST` is no longer listed

#### Scenario: Manager cannot delete a warehouse that has stock
*   **Given** warehouse `OKC1` has stock in location `C-N-15-1`
*   **When** I delete `OKC1`
*   **Then** the API returns `409` with `{ "message": "Warehouse has stock, employees, routes, or orders. Deactivate it instead." }`

### US-3.4 — Define slots and bins
#### Scenario: Clerk generates locations for an aisle
*   **Given** warehouse `OKC1` has no locations in aisle `C`
*   **When** I generate aisle `C`, sides `N` and `S`, sections `1`–`20`, levels `1`–`4`
*   **Then** 160 locations are created
*   **And** level 1 locations have type `PICK` and levels 2–4 have type `RESERVE`

#### Scenario: Generated range skips existing locations
*   **Given** location `C-N-15-1` already exists
*   **When** I generate aisle `C`, side `N`, section `15`, levels `1`–`2`
*   **Then** only `C-N-15-2` is created
*   **And** the response lists `C-N-15-1` as skipped

#### Scenario: Clerk enters an invalid location code
*   **When** I add location `C-E-15-1`
*   **Then** the API returns `400` with `{ "message": "Location code must look like C-N-15-1." }`

#### Scenario: Clerk cannot delete a location that holds stock
*   **Given** location `C-N-15-2` holds 48 units
*   **When** I delete `C-N-15-2`
*   **Then** the API returns `409` with `{ "message": "Location has stock and cannot be deleted." }`

### US-3.5 — Define dock doors
#### Scenario: Clerk adds a receiving door
*   **When** I add door `R1` with type `RECEIVING` to `OKC1`
*   **Then** `R1` appears in the warehouse's door list

#### Scenario: Duplicate door number
*   **Given** door `R1` exists in `OKC1`
*   **When** I add door `R1` again
*   **Then** the API returns `409` with `{ "message": "Door number already exists in this warehouse." }`

---

## Data Ownership & Isolation

| Rule | Requirement |
|---|---|
| **Read scope** | Office roles read all warehouses; floor roles read only their own warehouse's locations. |
| **Write scope** | `MANAGER`, `INVENTORY_CLERK` create/update; `MANAGER` deletes warehouses. |
| **Cross-warehouse** | A location or door id from another warehouse in the URL → `404`. |
| **Implementation** | `getWarehouseOr404(req, id)` helper in `app/authorization/`. |

## API Requirements

| Method | Endpoint | Auth | Roles | Purpose |
|---|---|---|---|---|
| `GET` | `/warehouse/warehouses` | Yes | Office | List warehouses |
| `POST` | `/warehouse/warehouses` | Yes | MANAGER, INVENTORY_CLERK | Add |
| `PUT` | `/warehouse/warehouses/:id` | Yes | MANAGER, INVENTORY_CLERK | Update |
| `DELETE` | `/warehouse/warehouses/:id` | Yes | MANAGER | Delete (rules FR-003) |
| `GET` | `/warehouse/warehouses/:id/locations?aisle=&type=&empty=` | Yes | All except DRIVER | List/search locations |
| `POST` | `/warehouse/warehouses/:id/locations` | Yes | MANAGER, INVENTORY_CLERK | Add one location |
| `POST` | `/warehouse/warehouses/:id/locations/generate` | Yes | MANAGER, INVENTORY_CLERK | Generate a range |
| `PUT` / `DELETE` | `/warehouse/locations/:locationId` | Yes | MANAGER, INVENTORY_CLERK | Update / delete location |
| `GET` / `POST` | `/warehouse/warehouses/:id/doors` | Yes | Office | List / add doors |
| `DELETE` | `/warehouse/doors/:doorId` | Yes | MANAGER, INVENTORY_CLERK | Delete door |

**Generate request:**
```json
{ "aisle": "C", "sides": ["N", "S"], "sectionFrom": 1, "sectionTo": 20, "levelFrom": 1, "levelTo": 4, "capacityCases": 40 }
```
**Generate response** (`201`):
```json
{ "created": 160, "skipped": [] }
```

## Screen Requirements

### [View: Warehouses] — route `warehouses` · ![Warehouse list](../docs/ui/feature-3/warehouse-list.png)
*   Path **Office → Warehouse → Warehouse Info**. Table: Code, Name, City, Phone, Active, row actions **Edit** / **Delete**.
*   Primary action **+ Add Warehouse**. Empty state **"No warehouses yet. Add your first warehouse."**

### [View: Warehouse Edit] — route `warehouse-edit` · ![Warehouse edit](../docs/ui/feature-3/warehouse-edit.png)
*   Address form plus a **Doors** card (door number, type, delete icon) and **+ Add Door**.
*   **Save** / **Cancel**; **Deactivate** when delete is blocked.

### [View: Locations] — route `locations` · ![Locations](../docs/ui/feature-3/locations.png)
*   Filters: Aisle, Type (Pick/Reserve), Empty only. Table: Code, Type, Capacity, Item, Qty, Active.
*   **Generate Locations** dialog with aisle, sides, section and level ranges; result message **"160 locations created, 0 skipped."**

---

## Definition of Done

*   [ ] FR-001 – FR-010 implemented; SC-001 – SC-003 met
*   [ ] Every Gherkin scenario has an automated test; `npm test` passes
*   [ ] Unique index on (`warehouseId`, `code`) for locations and doors
*   [ ] Reference docs updated; merged to `dev` through a pull request

## Out of Scope

*   Graphical floor map or slotting optimization
*   Mixed-item bins
*   Temperature zones and hazardous-material rules
