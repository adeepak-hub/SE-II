# Feature: Order Book Reports

**Feature ID:** 17
**Branch pattern:** `feature/17-order-book-reports`
**Status:** Ready
**Created:** 2026-12-09
**Author:** Amith Deepak
**Input:** Office users generate the order book — the catalog stores order from — filter it by department, optionally price it for one store's discount, and export it as a printable PDF or CSV.
**Depends on:** [Feature 4](feature-4-item-catalog-management.md), [Feature 6](feature-6-customer-management.md)
**Related:** Customer Order Form · Screens: [order-book.png](../docs/ui/feature-17/order-book.png)

---

## User Stories

### US-17.1: Generate order book
**As an** inventory clerk **I want to** generate an order book of all active items grouped by department **so that** stores know what they can order and at what price.
**Priority:** P1

### US-17.2: Filter order book by department
**As an** inventory clerk **I want to** choose one or more departments **so that** I can send a store only the sections it buys.
**Priority:** P2

### US-17.3: Export printable order book
**As an** inventory clerk **I want to** export the order book as a printable PDF or a CSV **so that** I can print it for drivers to leave at stores or email it.
**Priority:** P1

---

## Functional Requirements

- **FR-001**: The order book MUST list active items only, grouped by department (alphabetical) and sorted by description within each department.
- **FR-002**: Each row shows SKU, item UPC, description, case qty, unit price, and an empty **Order Qty** column for stores to write in.
- **FR-003**: Optional filters: departments (multi-select, default all) and **in stock only** (on hand > 0 in the user's warehouse).
- **FR-004**: Optional **Store**: when chosen, the report shows the store name and number in the header and a **Your Price** column = unit price less the store's discount (Feature 12 rounding rule).
- **FR-005**: The header shows the company name, "Order Book", the generated date, and the filters used; each page shows page *n* of *m*.
- **FR-006**: Export formats: PDF (letter size, portrait, repeating column headers, department page breaks) and CSV (one row per item with a `department` column).
- **FR-007**: The on-screen preview MUST load within 3 seconds for 5,000 active items (paged 100 rows at a time).
- **FR-008**: `MANAGER` and `INVENTORY_CLERK` may generate and export.

## Assumptions

- Prices are current item prices at the time of generation; the book shows **"Prices subject to change"** in the footer.
- Order book distribution (email/print) is done by staff outside the system.

## Edge Cases

- Filter returns no items → **"No active items in the selected departments."** and export buttons disabled.
- Store with 0% discount → **Your Price** equals Unit Price.
- Description with commas or quotes → CSV values are quoted correctly.
- Very large book (> 200 pages) → PDF is generated in the background and the user gets a download link when ready.

## Success Criteria

- **SC-001**: PDF and CSV contain exactly the same items as the on-screen preview (tested).
- **SC-002**: A clerk produces a filtered, store-priced PDF in under 1 minute.
- **SC-003**: Every Gherkin scenario has at least one automated test.

---

## Key Entities

- **Order Book**: a generated, read-only report of orderable items (not stored).
- **Report Run**: a log of who generated which report with which filters.

## Initial Data Model

No new business tables (reads `items`, `departments`, `inventory`, `customers`).

### `report_runs`
| Field | Type | Rules |
|---|---|---|
| `id` | INTEGER PK | |
| `reportType` | VARCHAR(30) | `ORDER_BOOK` |
| `filters` | JSON | Departments, store, in-stock flag |
| `format` | ENUM | `SCREEN`, `PDF`, `CSV` |
| `rowCount` | INTEGER | |
| `userId` | INTEGER FK | |
| `createdAt` | DATETIME | |

---

## Acceptance Criteria (Gherkin)

### US-17.1 — Generate order book
#### Scenario: Clerk generates the full order book
*   **Given** there are active items in `Beverages` and `Snacks` and one inactive item
*   **When** I open **Office → Items → Reports → Order Book** and click **Generate**
*   **Then** I see `Beverages` then `Snacks` sections sorted by description
*   **And** the inactive item is not listed

#### Scenario: No items match
*   **Given** department `Household` has no active items
*   **When** I generate the order book for `Household` only
*   **Then** I see **"No active items in the selected departments."**
*   **And** **Export PDF** and **Export CSV** are disabled

### US-17.2 — Filter by department
#### Scenario: Clerk filters to one department
*   **When** I select department `Beverages` and click **Generate**
*   **Then** only `Beverages` items are listed
*   **And** the header shows **Departments: Beverages**

#### Scenario: Store pricing
*   **Given** store `2222` has discount `5` and SKU `240` unit price is `2.85`
*   **When** I choose store `2222` and generate
*   **Then** SKU `240` shows **Your Price** `2.71`

### US-17.3 — Export printable order book
#### Scenario: Export PDF
*   **When** I click **Export PDF**
*   **Then** a PDF downloads with the company name, generated date, department page breaks, and **Order Qty** column
*   **And** a `report_runs` row is saved with format `PDF`

#### Scenario: Export CSV
*   **When** I click **Export CSV**
*   **Then** a CSV downloads with columns `department,sku,itemUpc,description,caseQty,unitPrice`

#### Scenario: Worker cannot run reports
*   **Given** I am signed in as a `WAREHOUSE_WORKER`
*   **When** I request `GET /warehouse/reports/order-book`
*   **Then** the API returns `403`

---

## Data Ownership & Isolation

| Rule | Requirement |
|---|---|
| **Read scope** | Item catalog is company-wide; the in-stock filter uses `req.user.warehouseId`. |
| **Roles** | `MANAGER`, `INVENTORY_CLERK` (`403` otherwise). |
| **Pricing** | Store prices are computed server-side from the store's discount. |

## API Requirements

| Method | Endpoint | Auth | Roles | Purpose |
|---|---|---|---|---|
| `GET` | `/warehouse/reports/order-book?departmentIds=1,3&customerId=&inStock=&page=` | Yes | MANAGER, INVENTORY_CLERK | JSON preview |
| `GET` | `/warehouse/reports/order-book.pdf?…` | Yes | MANAGER, INVENTORY_CLERK | Printable PDF |
| `GET` | `/warehouse/reports/order-book.csv?…` | Yes | MANAGER, INVENTORY_CLERK | CSV export |

**Preview response** (`200`):
```json
{ "generatedAt": "2026-12-09T15:00:00Z", "store": { "number": "2222", "discountPercent": 5 },
  "departments": [ { "name": "Beverages", "items": [
    { "sku": "240", "itemUpc": "613008733155", "description": "Arizona Arnold Palmer Lite...", "caseQty": 24,
      "unitPrice": "2.85", "yourPrice": "2.71" } ] } ], "page": 1, "pageCount": 3 }
```

## Screen Requirements

### [View: Order Book] — route `report-order-book` · ![Order book](../docs/ui/feature-17/order-book.png)
*   Path **Office → Items → Reports** (and **Office → Stores → Reports**).
*   Filters: Departments (chips), Store (optional), In stock only; **Generate**.
*   Preview table grouped by department; buttons **Export PDF**, **Export CSV**, **Print**.

---

## Definition of Done

*   [ ] FR-001 – FR-008 implemented; SC-001 – SC-003 met
*   [ ] Every Gherkin scenario has an automated test; `npm test` passes
*   [ ] Reference docs updated; merged to `dev` through a pull request

## Out of Scope

*   Manager analytics reports (out-of-stock history, supplier fill rate, delivery differences, monthly units shipped) — planned as a later "Management Reports" feature using data captured in Features 10, 13, 14, and 16
*   Scheduled/emailed reports
*   Custom report builder
