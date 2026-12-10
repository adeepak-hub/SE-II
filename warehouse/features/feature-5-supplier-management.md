# Feature: Supplier Management

**Feature ID:** 5
**Branch pattern:** `feature/5-supplier-management`
**Status:** Ready
**Created:** 2026-12-09
**Author:** Amith Deepak
**Input:** Office users add, update, and deactivate suppliers (name, address, ship days, terms, minimum order, our account number) and keep each supplier's case cost for the items they sell us.
**Depends on:** [Feature 1](feature-1-user-auth-access-control.md), [Feature 4](feature-4-item-catalog-management.md)
**Related:** Supplier Order Form · Inventory spreadsheet · Screens: [supplier-list.png](../docs/ui/feature-5/supplier-list.png), [supplier-edit.png](../docs/ui/feature-5/supplier-edit.png)

---

## User Stories

### US-5.1: Add suppliers
**As an** inventory clerk **I want to** add a supplier with address, ship days, terms, and minimum order **so that** I can order stock from them.
**Priority:** P1

### US-5.2: Update suppliers
**As an** inventory clerk **I want to** update a supplier's contact details, ship days, terms, or minimum order **so that** orders use current information.
**Priority:** P2

### US-5.3: Deactivate suppliers
**As an** inventory clerk **I want to** deactivate a supplier we no longer use **so that** no new orders go to them while history is kept.
**Priority:** P2

### US-5.4: Maintain supplier item prices
**As an** inventory clerk **I want to** record the case cost each supplier charges for an item, with an effective date **so that** supplier orders are priced correctly.
**Priority:** P1

---

## Functional Requirements

- **FR-001**: A supplier MUST have `supplierNumber` (unique), `name`, `address1`, `city`, `state`, `zip`, `phone`; `email` is optional but required to send orders by email (Feature 9).
- **FR-002**: `shipDays` (lead time, 1–60), `terms` (e.g. `Net 15`), and `minOrderCases` (≥ 0) MUST be stored; `accountNumber` is our customer number at the supplier and prints on orders.
- **FR-003**: Suppliers MUST NOT be deleted; they MAY be deactivated. A supplier with open (`DRAFT` or `SUBMITTED`) orders MUST NOT be deactivated.
- **FR-004**: A supplier item price MUST have `supplierId`, `itemId`, `caseCost` (> 0), and `effectiveDate`; (`supplierId`, `itemId`, `effectiveDate`) is unique.
- **FR-005**: The **current** case cost is the price with the latest `effectiveDate` on or before today.
- **FR-006**: A future-dated price MAY be entered; it becomes current on its effective date. Past prices MUST NOT be edited after an order used them.
- **FR-007**: Inactive suppliers MUST NOT appear in supplier pickers for new orders.
- **FR-008**: `MANAGER` and `INVENTORY_CLERK` may add, update, deactivate, and maintain prices.

## Assumptions

- An item can be bought from more than one supplier; the item's primary supplier is used when generating orders from min/max.
- Costs are per **case** (e.g. `34.20` for 24 units).

## Edge Cases

- Duplicate supplier number → `409` `"Supplier number already exists."`
- Case cost `0` or negative → `400` `"Case cost must be greater than 0."`
- Two prices with the same effective date for the same item → `409`.
- Deactivating a supplier that is the primary supplier for items → allowed with a warning listing the items to reassign.
- No current price for an item → it can still be ordered but the line shows **"No cost on file"** and the order cannot be submitted (Feature 9).

## Success Criteria

- **SC-001**: The correct current case cost is chosen for 100% of tested date combinations.
- **SC-002**: A clerk can add a supplier with 10 item prices in under 5 minutes.
- **SC-003**: Every Gherkin scenario has at least one automated test.

---

## Key Entities

- **Supplier**: a manufacturer or vendor the wholesaler buys from.
- **Supplier Item Price**: the dated case cost a supplier charges for one item.

## Initial Data Model

### `suppliers`
| Field | Type | Rules |
|---|---|---|
| `id` | INTEGER PK | |
| `supplierNumber` | VARCHAR(10) | Required, unique |
| `name` | VARCHAR(100) | Required |
| `address1`, `city`, `state`, `zip`, `phone` | VARCHAR | Required |
| `email` | VARCHAR(100) | Optional, valid email |
| `accountNumber` | VARCHAR(20) | Our customer number at the supplier |
| `shipDays` | TINYINT | 1–60 |
| `terms` | VARCHAR(20) | e.g. `Net 15` |
| `minOrderCases` | INTEGER | ≥ 0 |
| `isActive` | BOOLEAN | Default `true` |

### `supplier_item_prices`
| Field | Type | Rules |
|---|---|---|
| `id` | INTEGER PK | |
| `supplierId` | INTEGER FK | → `suppliers.id` |
| `itemId` | INTEGER FK | → `items.id` |
| `caseCost` | DECIMAL(10,2) | > 0 |
| `effectiveDate` | DATE | Required |
| Unique | (`supplierId`, `itemId`, `effectiveDate`) | |

**Associations:** `Supplier hasMany SupplierItemPrice`, `Item hasMany SupplierItemPrice`, `Supplier hasMany Item (as primary)`.

---

## Acceptance Criteria (Gherkin)

### US-5.1 — Add suppliers
#### Scenario: Clerk adds a supplier
*   **Given** I am signed in as an `INVENTORY_CLERK`
*   **When** I add supplier `AZ01` named `Arizona` with ship days `14`, terms `Net 15`, minimum order `20` cases
*   **Then** the API returns `201` and `Arizona` appears in the supplier list

#### Scenario: Duplicate supplier number
*   **Given** supplier `AZ01` exists
*   **When** I add another supplier `AZ01`
*   **Then** the API returns `409` with `{ "message": "Supplier number already exists." }`

#### Scenario: Ship days out of range
*   **When** I add a supplier with ship days `0`
*   **Then** I see **"Ship days must be between 1 and 60."**

### US-5.2 — Update suppliers
#### Scenario: Clerk updates the minimum order
*   **Given** supplier `AZ01` has minimum order `20`
*   **When** I change it to `25` and save
*   **Then** the API returns `200` and the supplier shows minimum order `25`

### US-5.3 — Deactivate suppliers
#### Scenario: Clerk deactivates a supplier with no open orders
*   **Given** supplier `OLD1` has no `DRAFT` or `SUBMITTED` orders
*   **When** I click **Deactivate**
*   **Then** `OLD1` shows **Inactive** and is not offered for new supplier orders

#### Scenario: Supplier with open orders cannot be deactivated
*   **Given** supplier `AZ01` has a `SUBMITTED` order
*   **When** I deactivate `AZ01`
*   **Then** the API returns `409` with `{ "message": "Supplier has open orders and cannot be deactivated." }`

### US-5.4 — Maintain supplier item prices
#### Scenario: Clerk adds a case cost
*   **Given** supplier `AZ01` and SKU `240` exist
*   **When** I add case cost `34.20` effective `2026-12-01`
*   **Then** the current case cost of SKU `240` from `AZ01` is `34.20`

#### Scenario: Future price becomes current on its date
*   **Given** SKU `240` from `AZ01` costs `34.20` effective `2026-12-01` and `35.00` effective `2027-01-01`
*   **When** the current cost is requested on `2026-12-15`
*   **Then** it is `34.20`
*   **And** on `2027-01-02` it is `35.00`

#### Scenario: Invalid case cost
*   **When** I add case cost `0`
*   **Then** the API returns `400` with `{ "message": "Case cost must be greater than 0." }`

---

## Data Ownership & Isolation

| Rule | Requirement |
|---|---|
| **Read scope** | Suppliers and prices are company-wide; office roles read them. |
| **Write scope** | `MANAGER`, `INVENTORY_CLERK`. Floor and truck roles get `403`. |
| **Price history** | Prices used by a submitted order are read-only (`409` on edit/delete). |

## API Requirements

| Method | Endpoint | Auth | Roles | Purpose |
|---|---|---|---|---|
| `GET` | `/warehouse/suppliers?search=&active=` | Yes | Office | List |
| `POST` | `/warehouse/suppliers` | Yes | MANAGER, INVENTORY_CLERK | Add |
| `PUT` | `/warehouse/suppliers/:id` | Yes | MANAGER, INVENTORY_CLERK | Update / deactivate |
| `GET` | `/warehouse/suppliers/:id/prices?current=true` | Yes | Office | Item prices |
| `POST` | `/warehouse/suppliers/:id/prices` | Yes | MANAGER, INVENTORY_CLERK | Add price |
| `DELETE` | `/warehouse/supplier-prices/:priceId` | Yes | MANAGER, INVENTORY_CLERK | Remove unused price |

**Add price request / response** (`201`):
```json
{ "itemId": 1, "caseCost": 34.20, "effectiveDate": "2026-12-01" }
```
```json
{ "id": 77, "supplierId": 4, "itemId": 1, "sku": "240", "caseCost": "34.20", "effectiveDate": "2026-12-01" }
```

## Screen Requirements

### [View: Suppliers] — route `suppliers` · ![Supplier list](../docs/ui/feature-5/supplier-list.png)
*   Path **Office → Suppliers → Supplier Info**. Table: Number, Name, Phone, Ship Days, Terms, Min Order, Active.
*   **+ Add Supplier**; search box; empty state **"No suppliers yet."**

### [View: Supplier Edit] — route `supplier-edit` · ![Supplier edit](../docs/ui/feature-5/supplier-edit.png)
*   Tabs **Details** and **Item Prices**.
*   Details: address, phone, email, account number, ship days, terms, minimum order; **Save**, **Deactivate**.
*   Item Prices: table SKU, Description, Case Cost, Effective Date; **+ Add Price** dialog with item picker (SKU/UPC search), cost, and date.

---

## Definition of Done

*   [ ] FR-001 – FR-008 implemented; SC-001 – SC-003 met
*   [ ] Every Gherkin scenario has an automated test; `npm test` passes
*   [ ] Current-price rule implemented once in a shared service and reused by Feature 9
*   [ ] Reference docs updated; merged to `dev` through a pull request

## Out of Scope

*   Supplier portals and electronic catalogs (EDI 832)
*   Quantity-break and promotional supplier pricing
*   Paying supplier invoices
