# Feature: Supplier Order Management

**Feature ID:** 9
**Branch pattern:** `feature/9-supplier-order-management`
**Status:** Ready
**Created:** 2026-12-09
**Author:** Amith Deepak
**Input:** Inventory clerks create purchase orders to suppliers by hand or automatically from item min/max levels, recalculate min/max from shipping history, and submit and send the order (Supplier Order Form).
**Depends on:** [Feature 4](feature-4-item-catalog-management.md), [Feature 5](feature-5-supplier-management.md); uses shipped history from [Feature 14](feature-14-shipping.md)
**Related:** Supplier Order Form · Inventory spreadsheet · [ADR-0005 Order status workflow](../docs/adr/0005-order-status-state-machines.md) · Screens: [supplier-order-list.png](../docs/ui/feature-9/supplier-order-list.png), [supplier-order-edit.png](../docs/ui/feature-9/supplier-order-edit.png), [generate-orders.png](../docs/ui/feature-9/generate-orders.png)

---

## User Stories

### US-9.1: Maintain supplier orders manually
**As an** inventory clerk **I want to** create a draft order for a supplier and add, change, or remove lines (SKU, cases) **so that** I can buy what we need.
**Priority:** P1

### US-9.2: Generate supplier orders from min/max
**As an** inventory clerk **I want** the system to build draft orders for every item at or below its minimum **so that** I do not have to check each item by hand.
**Priority:** P1

### US-9.3: Recalculate item min/max from history
**As an** inventory clerk **I want** min and max for each item recalculated from recent shipments and supplier lead time **so that** we stop running out of fast sellers and overstocking slow ones.
**Priority:** P2

### US-9.4: Submit and send supplier order
**As an** inventory clerk **I want to** submit a draft order and email or print it to the supplier **so that** the supplier ships it and receiving can expect it.
**Priority:** P1

---

## Functional Requirements

- **FR-001**: A supplier order MUST have a unique `poNumber` (`PO-` + 6 digits, generated), `supplierId`, `warehouseId`, `orderDate`, `status`, and one or more lines before submit.
- **FR-002**: Statuses: `DRAFT → SUBMITTED → RECEIVING → RECEIVED → PUTTING_AWAY → PUT_AWAY`, plus `CANCELLED` from `DRAFT` or `SUBMITTED` only (see ADR-0005).
- **FR-003**: Lines MAY be added, changed, or removed only while `DRAFT`. A line has `itemId`, `casesOrdered` (> 0) and `caseCost` copied from the supplier's current price (Feature 5) when the line is saved. The same item MUST NOT appear twice on one order.
- **FR-004**: Only active items with an active supplier price from the order's supplier MAY be added.
- **FR-005**: **Generate from min/max** — for each active item whose primary supplier is selected (or all suppliers) and where `onHand + onOrder ≤ minQty`, order `ceil((maxQty − onHand − onOrder) / caseQty)` cases. One `DRAFT` order is created per supplier; items already on an open draft for that supplier are updated, not duplicated.
- **FR-006**: The order total in cases MUST be ≥ the supplier's `minOrderCases` to submit; otherwise submit is blocked with the shortfall.
- **FR-007**: **Recalculate min/max** — using units shipped in the last 8 weeks (Feature 14): `avgDaily = shipped ÷ 56`; `min = ceil(avgDaily × (shipDays + 7))`; `max = min + ceil(avgDaily × 14)`; both rounded up to whole cases. Items with no shipments keep their current values. The clerk previews changes before applying.
- **FR-008**: Submit sets `SUBMITTED`, `submittedAt`, `submittedBy`, and `expectedDate = orderDate + supplier.shipDays`. Submitted orders are read-only.
- **FR-009**: Send MUST produce the Supplier Order Form (company "Ordered by", supplier "Ordered from", our account number, order date, PO number, lines SKU / description / cases / case cost / total, order total, authorized by) as a PDF, and email it to the supplier's email or open it for printing. `sentAt` and `sentMethod` (`EMAIL`/`PRINT`) are recorded.
- **FR-010**: `onOrder` for an item = cases × caseQty on `SUBMITTED` and `RECEIVING` orders not yet received.
- **FR-011**: `MANAGER` and `INVENTORY_CLERK` may use this feature.

## Assumptions

- Quantities in min/max and on hand are units; orders are in cases.
- Email is sent through the server's SMTP settings (configured in `.env`).
- Receiving (Feature 10) moves orders past `SUBMITTED`.

## Edge Cases

- Generate when nothing is at or below min → `200` with `"No items need ordering."`
- Item has no current price for its primary supplier → skipped and listed under **"Skipped — no cost on file"**.
- Supplier has no email and **Email** is chosen → `400` `"Supplier has no email address. Print the order instead."`
- Below supplier minimum (e.g. 12 of 20 cases) → `409` `"Order is 8 cases below the supplier minimum of 20."`
- Cancel a `RECEIVING` order → `409` `"Only draft or submitted orders can be cancelled."`
- Recalculated min equals max (very slow item) → max set to min + 1 case.

## Success Criteria

- **SC-001**: Generated case quantities match the spreadsheet formula for the sample data (e.g. SKU 240: on hand 150, min 200, max 300, case 24 → 7 cases).
- **SC-002**: A clerk generates, reviews, and submits orders for all suppliers in under 10 minutes.
- **SC-003**: Every Gherkin scenario has at least one automated test.

---

## Key Entities

- **Supplier Order (PO)**: a request to a supplier for cases of items, with a status workflow.
- **Supplier Order Line**: one item and the number of cases ordered at a case cost.
- **Min/Max**: per-item reorder point and order-up-to level in units (on `items`).

## Initial Data Model

### `supplier_orders`
| Field | Type | Rules |
|---|---|---|
| `id` | INTEGER PK | |
| `poNumber` | VARCHAR(12) | Unique, generated |
| `supplierId` | INTEGER FK | → `suppliers.id` |
| `warehouseId` | INTEGER FK | → `warehouses.id` |
| `status` | ENUM | See FR-002 |
| `orderDate` / `expectedDate` | DATE | |
| `source` | ENUM | `MANUAL`, `MIN_MAX` |
| `createdBy` / `submittedBy` | INTEGER FK | → `users.id` |
| `submittedAt` / `sentAt` | DATETIME | |
| `sentMethod` | ENUM | `EMAIL`, `PRINT` |
| `receivingDoorId` | INTEGER FK | Set in Feature 10 |
| `estimatedPutAwayMinutes` | INTEGER | Set in Feature 10 |

### `supplier_order_lines`
| Field | Type | Rules |
|---|---|---|
| `id` | INTEGER PK | |
| `supplierOrderId` | INTEGER FK | → `supplier_orders.id`, cascade |
| `itemId` | INTEGER FK | → `items.id`; unique per order |
| `casesOrdered` | INTEGER | > 0 |
| `caseCost` | DECIMAL(10,2) | Copied from supplier price |
| `casesReceived` | INTEGER | Feature 10, default 0 |
| `casesPutAway` | INTEGER | Feature 11, default 0 |

**Associations:** `SupplierOrder belongsTo Supplier`, `SupplierOrder hasMany SupplierOrderLine`, `SupplierOrderLine belongsTo Item`.

---

## Acceptance Criteria (Gherkin)

### US-9.1 — Maintain supplier orders manually
#### Scenario: Clerk creates a draft order
*   **Given** supplier `Arizona` has a current case cost `34.20` for SKU `240`
*   **When** I click **+ New Order**, choose `Arizona`, add SKU `240` with `10` cases, and save
*   **Then** the API returns `201` with status `DRAFT`, a PO number, and a line total `342.00`

#### Scenario: Adding an item the supplier does not sell
*   **Given** supplier `Arizona` has no price for SKU `7001`
*   **When** I add SKU `7001` to the Arizona order
*   **Then** the API returns `400` with `{ "message": "Arizona has no cost on file for SKU 7001." }`

#### Scenario: Editing a submitted order
*   **Given** order `PO-000101` is `SUBMITTED`
*   **When** I change a line quantity
*   **Then** the API returns `409` with `{ "message": "Only draft orders can be changed." }`

### US-9.2 — Generate supplier orders from min/max
#### Scenario: Generate orders for items below minimum
*   **Given** SKU `240` has on hand `150`, on order `0`, min `200`, max `300`, case qty `24`, primary supplier `Arizona`
*   **When** I click **Generate Orders** for `Arizona`
*   **Then** a `DRAFT` order for `Arizona` contains SKU `240` with `7` cases
*   **And** items above their minimum are not on the order

#### Scenario: Nothing needs ordering
*   **Given** every Arizona item has on hand plus on order above its minimum
*   **When** I click **Generate Orders** for `Arizona`
*   **Then** I see **"No items need ordering."** and no order is created

#### Scenario: Item without a cost is skipped
*   **Given** SKU `2298` is below minimum but has no current Arizona price
*   **When** I generate orders
*   **Then** SKU `2298` is listed under **"Skipped — no cost on file"**

### US-9.3 — Recalculate min/max
#### Scenario: Recalculate from shipping history
*   **Given** SKU `240` shipped `560` units in the last 8 weeks and Arizona ship days are `14`
*   **When** I preview **Recalculate Min/Max** and apply it
*   **Then** SKU `240` min becomes `216` and max becomes `360` (rounded to whole cases of 24)

#### Scenario: Item with no shipments keeps its values
*   **Given** SKU `4202` shipped `0` units in 8 weeks
*   **When** I apply the recalculation
*   **Then** SKU `4202` min and max are unchanged

### US-9.4 — Submit and send supplier order
#### Scenario: Clerk submits and emails an order
*   **Given** draft `PO-000101` for `Arizona` totals `24` cases and Arizona's minimum is `20`
*   **When** I click **Submit** and then **Email**
*   **Then** status becomes `SUBMITTED` with expected date order date + 14 days
*   **And** a Supplier Order Form PDF is emailed to Arizona and `sentMethod` is `EMAIL`

#### Scenario: Order below supplier minimum
*   **Given** draft `PO-000102` totals `12` cases and the minimum is `20`
*   **When** I click **Submit**
*   **Then** the API returns `409` with `{ "message": "Order is 8 cases below the supplier minimum of 20." }`

#### Scenario: Supplier without email
*   **Given** supplier `Local Farms` has no email
*   **When** I click **Email** on its submitted order
*   **Then** the API returns `400` with `{ "message": "Supplier has no email address. Print the order instead." }`

#### Scenario: Clerk cancels a submitted order
*   **Given** `PO-000101` is `SUBMITTED`
*   **When** I click **Cancel Order** and confirm
*   **Then** status becomes `CANCELLED` and its cases no longer count as on order

---

## Data Ownership & Isolation

| Rule | Requirement |
|---|---|
| **Read scope** | Orders where `warehouseId = req.user.warehouseId` (managers: any warehouse). |
| **Write scope** | `MANAGER`, `INVENTORY_CLERK`; status changes only through the workflow endpoints. |
| **Cross-warehouse** | Another warehouse's order id → `404`. |
| **Cost scope** | `caseCost` is set by the server from supplier prices; a client-sent cost is ignored. |

## API Requirements

| Method | Endpoint | Auth | Roles | Purpose |
|---|---|---|---|---|
| `GET` | `/warehouse/supplier-orders?status=&supplierId=` | Yes | Office | List |
| `POST` | `/warehouse/supplier-orders` | Yes | MANAGER, INVENTORY_CLERK | Create draft |
| `GET` / `PUT` / `DELETE` | `/warehouse/supplier-orders/:id` | Yes | MANAGER, INVENTORY_CLERK | Read / update draft / delete draft |
| `POST` / `PUT` / `DELETE` | `/warehouse/supplier-orders/:id/lines[/:lineId]` | Yes | MANAGER, INVENTORY_CLERK | Maintain lines (draft only) |
| `POST` | `/warehouse/supplier-orders/generate` | Yes | MANAGER, INVENTORY_CLERK | Generate from min/max |
| `POST` | `/warehouse/items/min-max/recalculate?apply=false` | Yes | MANAGER, INVENTORY_CLERK | Preview (or apply) min/max |
| `POST` | `/warehouse/supplier-orders/:id/submit` | Yes | MANAGER, INVENTORY_CLERK | Submit |
| `POST` | `/warehouse/supplier-orders/:id/send` | Yes | MANAGER, INVENTORY_CLERK | `{ "method": "EMAIL" | "PRINT" }` |
| `GET` | `/warehouse/supplier-orders/:id/form.pdf` | Yes | Office | Supplier Order Form PDF |
| `POST` | `/warehouse/supplier-orders/:id/cancel` | Yes | MANAGER, INVENTORY_CLERK | Cancel |

**Generate request / response** (`201`):
```json
{ "supplierIds": [4] }
```
```json
{ "orders": [ { "id": 101, "poNumber": "PO-000101", "supplier": "Arizona", "lines": 9, "totalCases": 52 } ],
  "skipped": [ { "sku": "2298", "reason": "No cost on file" } ] }
```

## Screen Requirements

### [View: Supplier Orders] — route `supplier-orders` · ![Supplier orders](../docs/ui/feature-9/supplier-order-list.png)
*   Path **Office → Suppliers → Supplier Orders** (also **Office → Warehouse → Create Supplier Orders**).
*   Status filter chips; table PO #, Supplier, Order Date, Expected, Cases, Total, Status.
*   Actions **+ New Order**, **Generate Orders**, **Recalculate Min/Max**.

### [View: Supplier Order Edit] — route `supplier-order-edit` · ![Supplier order edit](../docs/ui/feature-9/supplier-order-edit.png)
*   Header: PO #, supplier, order date, status chip, supplier minimum and current case total (red when below).
*   Lines table: SKU, Description, On Hand, Min, Max, Cases, Case Cost, Line Total; inline case editing and delete icon (draft only); **+ Add Item** by SKU/UPC.
*   Buttons by status: **Save**, **Submit**, **Email**, **Print**, **Cancel Order**.

### [View: Generate Orders dialog] · ![Generate orders](../docs/ui/feature-9/generate-orders.png)
*   Supplier multi-select (default all), **Generate** button, result summary with created orders and skipped items.

---

## Definition of Done

*   [ ] FR-001 – FR-011 implemented; SC-001 – SC-003 met
*   [ ] Status changes go through one state-machine helper (ADR-0005) with tests for every allowed and blocked transition
*   [ ] PDF matches the Supplier Order Form fields
*   [ ] Every Gherkin scenario has an automated test; `npm test` passes
*   [ ] Reference docs updated; merged to `dev` through a pull request

## Out of Scope

*   EDI 850 purchase orders and supplier confirmations
*   Back-order tracking and partial shipments from suppliers (handled as differences in Feature 10)
*   Budget approval workflows
