# Feature: Item Catalog Management

**Feature ID:** 4
**Branch pattern:** `feature/4-item-catalog-management`
**Status:** Ready
**Created:** 2026-12-09
**Author:** Amith Deepak
**Input:** Office users add, update, deactivate, and look up the items the wholesaler stocks — SKU, item UPC, case UPC, description, department, case quantity, selling price, pick slot, and min/max levels (from the Inventory spreadsheet).
**Depends on:** [Feature 1](feature-1-user-auth-access-control.md), [Feature 3](feature-3-warehouse-management.md) (pick slots), [Feature 5](feature-5-supplier-management.md) (primary supplier, may be added after)
**Related:** [ADR-0003 MySQL](../docs/adr/0003-mysql-relational-database.md) · Screens: [item-list.png](../docs/ui/feature-4/item-list.png), [item-edit.png](../docs/ui/feature-4/item-edit.png)

---

## User Stories

### US-4.1: Add items
**As an** inventory clerk **I want to** add a new item with its SKU, UPCs, description, department, case quantity, price, and pick slot **so that** it can be ordered, received, and sold to stores.
**Priority:** P1

### US-4.2: Update items
**As an** inventory clerk **I want to** change an item's description, price, case quantity, pick slot, or min/max **so that** the catalog stays accurate.
**Priority:** P1

### US-4.3: Delete or deactivate items
**As an** inventory clerk **I want to** delete an item entered by mistake, or deactivate a discontinued item **so that** it is no longer ordered or sold while history is kept.
**Priority:** P2

### US-4.4: Look up items by SKU or UPC
**As a** warehouse worker **I want to** scan or type a SKU, item UPC, or case UPC **so that** I can see the item and where it is stored.
**Priority:** P1

---

## Functional Requirements

- **FR-001**: An item MUST have `sku` (1–10 digits), `itemUpc` (12 digits), `caseUpc` (12–14 digits), `description`, `departmentId`, `caseQty` (> 0), `unitPrice` (≥ 0.01).
- **FR-002**: `sku`, `itemUpc`, and `caseUpc` MUST each be unique across all items, and an item UPC MUST NOT equal any case UPC.
- **FR-003**: UPC check digits MUST be validated (UPC-A / GTIN rules).
- **FR-004**: An item MAY have a `pickSlotLocationId`; the location MUST be an active `PICK` location in the same warehouse and not assigned to another item.
- **FR-005**: `minQty` and `maxQty` are in **units**; when both are set, `minQty` MUST be less than `maxQty`.
- **FR-006**: An item MUST NOT be deleted once it appears on any order, inventory record, or count; it MUST be deactivated instead. Inactive items cannot be added to new orders.
- **FR-007**: Lookup MUST accept a SKU, item UPC, or case UPC in one search box and return the item with on-hand quantity by location for the user's warehouse.
- **FR-008**: The list view MUST support search by SKU, UPC, or description text, filter by department and active status, and pagination (25 per page).
- **FR-009**: Price changes MUST be stored in `item_price_history` with the old price, new price, user, and date.
- **FR-010**: `MANAGER` and `INVENTORY_CLERK` may add, update, and deactivate; all signed-in roles except `DRIVER` may look up.

## Assumptions

- Departments (e.g. Beverages, Snacks, Grocery, Household, Health & Beauty) are seeded reference data; maintaining them is out of scope.
- Case cost comes from supplier item prices (Feature 5); the item stores only the store **unit selling price**.
- On-hand and on-order quantities are calculated from inventory (Feature 11) and open supplier orders (Feature 9), not typed in.

## Edge Cases

- SKU already used by an inactive item → still `409` (SKUs are never reused).
- UPC with a wrong check digit → `400` `"UPC check digit is not valid."`
- Case quantity changed while a supplier order is open → allowed; open orders keep their ordered case count.
- Scan of an unknown barcode → `404` `"No item found for 613008799999."`
- Pick slot already assigned to another item → `409` `"Slot C-N-15-1 is assigned to SKU 240."`

## Success Criteria

- **SC-001**: A worker finds an item by scanning a UPC in under 2 seconds.
- **SC-002**: The database never holds two items with the same SKU or UPC (unique indexes + tests).
- **SC-003**: Every Gherkin scenario has at least one automated test.

---

## Key Entities

- **Item**: a product the wholesaler stocks and sells to stores, identified by SKU, item UPC, and case UPC.
- **Department**: a product grouping used for the order book and reports.
- **Item Price History**: a record of each change to the unit selling price.

## Initial Data Model

### `items`
| Field | Type | Rules |
|---|---|---|
| `id` | INTEGER PK | |
| `sku` | VARCHAR(10) | Required, unique, digits |
| `itemUpc` | CHAR(12) | Required, unique, check digit |
| `caseUpc` | VARCHAR(14) | Required, unique, check digit |
| `description` | VARCHAR(120) | Required |
| `departmentId` | INTEGER FK | → `departments.id` |
| `caseQty` | INTEGER | Required, > 0 |
| `unitPrice` | DECIMAL(10,2) | Selling price per unit to stores |
| `primarySupplierId` | INTEGER FK | → `suppliers.id`, nullable until Feature 5 |
| `pickSlotLocationId` | INTEGER FK | → `locations.id`, unique, nullable |
| `minQty` / `maxQty` | INTEGER | Units; min < max |
| `isActive` | BOOLEAN | Default `true` |

### `departments`
| Field | Type | Rules |
|---|---|---|
| `id` | INTEGER PK | |
| `name` | VARCHAR(50) | Unique; seeded |

### `item_price_history`
| Field | Type | Rules |
|---|---|---|
| `id` | INTEGER PK | |
| `itemId` | INTEGER FK | → `items.id` |
| `oldPrice` / `newPrice` | DECIMAL(10,2) | |
| `changedBy` | INTEGER FK | → `users.id` |
| `changedAt` | DATETIME | |

**Associations:** `Item belongsTo Department`, `Item belongsTo Supplier (primary)`, `Item belongsTo Location (pick slot)`, `Item hasMany ItemPriceHistory`.

---

## Acceptance Criteria (Gherkin)

### US-4.1 — Add items
#### Scenario: Clerk adds a new item
*   **Given** I am signed in as an `INVENTORY_CLERK`
*   **When** I add SKU `240`, item UPC `613008733155`, case UPC `613008833155`, description `Arizona Arnold Palmer Lite Half & Half`, department `Beverages`, case qty `24`, price `2.85`
*   **Then** the API returns `201` and SKU `240` appears in the item list

#### Scenario: Clerk adds an item with a duplicate SKU
*   **Given** SKU `240` exists
*   **When** I add another item with SKU `240`
*   **Then** the API returns `409` with `{ "message": "SKU 240 already exists." }`

#### Scenario: Clerk adds an item with a duplicate UPC
*   **Given** item UPC `613008733155` belongs to SKU `240`
*   **When** I add SKU `999` with item UPC `613008733155`
*   **Then** the API returns `409` with `{ "message": "UPC 613008733155 is already used by SKU 240." }`

#### Scenario: Clerk enters a UPC with a bad check digit
*   **When** I add an item with item UPC `613008733150`
*   **Then** the API returns `400` with `{ "message": "UPC check digit is not valid." }`

#### Scenario: Required fields missing
*   **When** I click **Save** with **Description** and **Case Qty** empty
*   **Then** I see **"Description is required."** and **"Case quantity must be greater than 0."**

### US-4.2 — Update items
#### Scenario: Clerk changes the price
*   **Given** SKU `240` has price `2.85`
*   **When** I change the price to `2.99` and save
*   **Then** the API returns `200`
*   **And** a price-history row shows old `2.85`, new `2.99`, and my user

#### Scenario: Min is not less than max
*   **When** I set min `300` and max `200` on SKU `240`
*   **Then** the API returns `400` with `{ "message": "Min must be less than max." }`

#### Scenario: Pick slot already assigned
*   **Given** slot `C-N-15-1` is assigned to SKU `240`
*   **When** I assign `C-N-15-1` to SKU `1976`
*   **Then** the API returns `409` with `{ "message": "Slot C-N-15-1 is assigned to SKU 240." }`

### US-4.3 — Delete or deactivate items
#### Scenario: Clerk deletes an unused item
*   **Given** SKU `99999` has never been ordered, stocked, or counted
*   **When** I delete it and confirm
*   **Then** the API returns `204`

#### Scenario: Clerk cannot delete an item with history
*   **Given** SKU `240` appears on a supplier order
*   **When** I delete SKU `240`
*   **Then** the API returns `409` with `{ "message": "Item has history. Deactivate it instead." }`

#### Scenario: Clerk deactivates an item
*   **When** I click **Deactivate** on SKU `240`
*   **Then** SKU `240` shows **Inactive** and cannot be added to new orders

### US-4.4 — Look up items
#### Scenario: Worker scans a case UPC
*   **Given** SKU `240` has case UPC `613008833155` and 48 units in `C-N-15-2`
*   **When** I scan `613008833155` on **Find Item**
*   **Then** I see SKU `240`, its description, pick slot `C-N-15-1`, and `C-N-15-2 — 48`

#### Scenario: Worker scans an unknown barcode
*   **When** I scan `613008799999`
*   **Then** I see **"No item found for 613008799999."**

---

## Data Ownership & Isolation

| Rule | Requirement |
|---|---|
| **Read scope** | The item catalog is shared by all warehouses; stock quantities in lookups are limited to `req.user.warehouseId` (managers may choose a warehouse). |
| **Write scope** | `MANAGER`, `INVENTORY_CLERK` only (`403` for others). |
| **Pick slot scope** | A pick slot from another warehouse than the editing user's → `404`. |

## API Requirements

| Method | Endpoint | Auth | Roles | Purpose |
|---|---|---|---|---|
| `GET` | `/warehouse/items?search=&departmentId=&active=&page=` | Yes | All except DRIVER | Search / list items |
| `GET` | `/warehouse/items/lookup/:code` | Yes | All except DRIVER | Find by SKU, item UPC, or case UPC (+ stock by location) |
| `GET` | `/warehouse/items/:id` | Yes | All except DRIVER | Item detail |
| `POST` | `/warehouse/items` | Yes | MANAGER, INVENTORY_CLERK | Add |
| `PUT` | `/warehouse/items/:id` | Yes | MANAGER, INVENTORY_CLERK | Update / deactivate (`isActive`) |
| `DELETE` | `/warehouse/items/:id` | Yes | MANAGER, INVENTORY_CLERK | Delete unused item |
| `GET` | `/warehouse/departments` | Yes | All | Department list |

**Create request:**
```json
{ "sku": "240", "itemUpc": "613008733155", "caseUpc": "613008833155",
  "description": "Arizona Arnold Palmer Lite Half & Half Green Tea Lemonade",
  "departmentId": 1, "caseQty": 24, "unitPrice": 2.85, "primarySupplierId": 4,
  "pickSlotLocationId": 120, "minQty": 200, "maxQty": 300 }
```
**Lookup response** (`200`):
```json
{ "id": 1, "sku": "240", "description": "Arizona Arnold Palmer Lite...", "caseQty": 24,
  "pickSlot": "C-N-15-1", "onHand": 150, "onOrder": 0,
  "stock": [ { "location": "C-N-15-1", "qty": 102 }, { "location": "C-N-15-2", "qty": 48 } ] }
```

## Screen Requirements

### [View: Items] — route `items` · ![Item list](../docs/ui/feature-4/item-list.png)
*   Path **Office → Items → Item Info**. Search box (SKU / UPC / description), Department and Active filters.
*   Table: SKU, Description, Dept, Case Qty, Price, On Hand, Min, Max, Active; row icons **Edit item**, **Delete item**.
*   **+ Add Item** primary action; empty search **"No items match your search."**

### [View: Item Edit] — route `item-edit` · ![Item edit](../docs/ui/feature-4/item-edit.png)
*   Fields: SKU, Item UPC, Case UPC, Description, Department, Case Qty, Unit Price, Primary Supplier, Pick Slot, Min, Max.
*   Read-only panel: On Hand, On Order, stock by location. Buttons **Save**, **Cancel**, **Deactivate**.

### [View: Find Item (handheld)] — route `floor-find-item` · ![Find item](../docs/ui/feature-11/find-item.png)
*   One scan/type field **Scan SKU or UPC**; result card with description, pick slot, and locations with quantities.

---

## Definition of Done

*   [ ] FR-001 – FR-010 implemented; SC-001 – SC-003 met
*   [ ] Every Gherkin scenario has an automated test; `npm test` passes
*   [ ] Unique indexes on `sku`, `itemUpc`, `caseUpc`, `pickSlotLocationId`
*   [ ] Seed loads the sample Inventory spreadsheet items
*   [ ] Reference docs updated; merged to `dev` through a pull request

## Out of Scope

*   Maintaining departments
*   Promotional pricing and store-specific prices (store discounts are Feature 6)
*   Item images and nutrition data
