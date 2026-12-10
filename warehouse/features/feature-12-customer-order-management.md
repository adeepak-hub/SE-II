# Feature: Customer Order Management

**Feature ID:** 12
**Branch pattern:** `feature/12-customer-order-management`
**Status:** Ready
**Created:** 2026-12-09
**Author:** Amith Deepak
**Input:** Office users enter store orders from the Customer Order Form, update drafts, delete or cancel orders, apply the store's discount to prices, and accept orders that stores send electronically.
**Depends on:** [Feature 4](feature-4-item-catalog-management.md), [Feature 6](feature-6-customer-management.md), [Feature 8](feature-8-delivery-route-management.md)
**Related:** Customer Order Form · [ADR-0005 Order status workflow](../docs/adr/0005-order-status-state-machines.md) · [ADR-0002 Security](../docs/adr/0002-security-and-role-based-access.md) · Screens: [customer-order-list.png](../docs/ui/feature-12/customer-order-list.png), [customer-order-edit.png](../docs/ui/feature-12/customer-order-edit.png)

---

## User Stories

### US-12.1: Add customer orders
**As an** inventory clerk **I want to** enter a store's order (store, PO number, delivery date, SKU and quantity lines) **so that** it can be picked and shipped.
**Priority:** P1

### US-12.2: Update draft customer orders
**As an** inventory clerk **I want to** change lines and details while the order is a draft, then submit it **so that** corrections are made before picking starts.
**Priority:** P1

### US-12.3: Delete or cancel customer orders
**As an** inventory clerk **I want to** delete a draft entered by mistake or cancel a submitted order the store no longer wants **so that** it is not picked or shipped.
**Priority:** P2

### US-12.4: Apply customer discount to prices
**As an** inventory clerk **I want** each line priced at the item's unit price less the store's discount **so that** totals match what the store expects to pay.
**Priority:** P1

### US-12.5: Receive customer orders electronically
**As a** store owner **I want to** send my order from my store system to the wholesaler's API **so that** I do not have to call or fax it in.
**Priority:** P2

---

## Functional Requirements

- **FR-001**: An order MUST have a generated `orderNumber` (`CO-` + 6 digits), an active `customerId`, `warehouseId`, `orderDate`, `deliveryDate`, `status`, and ≥ 1 line to submit. `customerPoNumber` is optional.
- **FR-002**: Statuses: `DRAFT → SUBMITTED → PICKING → PICKED → SHIPPED → LOADED → DELIVERED`, plus `CANCELLED` (ADR-0005).
- **FR-003**: A line has `itemId` and `qtyOrdered` (units, > 0). The same item MUST NOT appear twice; only active items may be ordered.
- **FR-004**: On save, `unitPrice` is copied from the item; `discountPercent` from the customer; `netUnitPrice = round(unitPrice × (1 − discount/100), 2)`; `lineTotal = netUnitPrice × qty`. Prices are frozen at submit.
- **FR-005**: `deliveryDate` MUST be a delivery day of the store's route (Feature 8) and not in the past. Stores without a route cannot have orders submitted.
- **FR-006**: Lines and header MAY change only in `DRAFT`. Submit sets `SUBMITTED`, `submittedAt`, and `estimatedPickMinutes = ceil(lines × 0.75 + total cases × 0.25)`.
- **FR-007**: `DRAFT` orders MAY be deleted. `SUBMITTED` orders MAY be cancelled with a reason. Orders in `PICKING` or later MUST NOT be cancelled or deleted.
- **FR-008**: Electronic orders arrive at `POST /warehouse/electronic-orders` with header `X-Api-Key`. The key identifies the customer; the order is created as `SUBMITTED` with `source = ELECTRONIC`. Unknown SKUs or inactive items reject the whole order with a list of bad lines.
- **FR-009**: Electronic orders MUST be idempotent per (`customerId`, `customerPoNumber`): resending the same PO returns the existing order (`200`) instead of creating a duplicate.
- **FR-010**: `MANAGER` and `INVENTORY_CLERK` may manage orders in the office.

## Assumptions

- Orders are in units (the Customer Order Form and BOL show quantity and unit price).
- Stock is reserved at picking, not at order entry; shortages show at pick time (Feature 13).

## Edge Cases

- Delivery date not a route day → `400` `"Route R10 delivers Mon, Wed, Fri."`
- Inactive store selected → `400` `"Customer 5555 is inactive."`
- Quantity `0` or decimal → `400` `"Quantity must be a whole number greater than 0."`
- Item price changes after submit → order keeps the frozen price.
- Electronic order with a bad key → `401`; with 3 good lines and 1 unknown SKU → `422` listing the unknown SKU; nothing saved.
- Cancel an order already `PICKING` → `409` `"Order is being picked and cannot be cancelled."`

## Success Criteria

- **SC-001**: Discounted line totals are correct to the cent for all tested discounts (0, 2.5, 5, 25%).
- **SC-002**: A clerk enters a 20-line order in under 4 minutes using SKU entry.
- **SC-003**: Duplicate electronic submissions never create a second order (tested).
- **SC-004**: Every Gherkin scenario has at least one automated test.

---

## Key Entities

- **Customer Order**: a store's request for items, with a status workflow from entry to delivery.
- **Customer Order Line**: one item, quantity, and frozen discounted price.

## Initial Data Model

### `customer_orders`
| Field | Type | Rules |
|---|---|---|
| `id` | INTEGER PK | |
| `orderNumber` | VARCHAR(12) | Unique, generated |
| `customerId` | INTEGER FK | → `customers.id` |
| `warehouseId` | INTEGER FK | → `warehouses.id` |
| `routeId` | INTEGER FK | Copied from customer at submit |
| `customerPoNumber` | VARCHAR(20) | Optional; unique per customer when present |
| `status` | ENUM | See FR-002 |
| `source` | ENUM | `MANUAL`, `ELECTRONIC` |
| `orderDate` / `deliveryDate` | DATE | |
| `discountPercent` | DECIMAL(5,2) | Snapshot of customer discount |
| `estimatedPickMinutes` | INTEGER | Set at submit |
| `cancelReason` | VARCHAR(255) | |
| `createdBy` / `submittedAt` | INTEGER FK / DATETIME | `createdBy` null for electronic |

### `customer_order_lines`
| Field | Type | Rules |
|---|---|---|
| `id` | INTEGER PK | |
| `customerOrderId` | INTEGER FK | Cascade |
| `itemId` | INTEGER FK | Unique per order |
| `qtyOrdered` | INTEGER | > 0 |
| `unitPrice` / `netUnitPrice` | DECIMAL(10,2) | FR-004 |
| `qtyPicked` / `qtyShipped` / `qtyDelivered` | INTEGER | Features 13, 14, 16 |

**Associations:** `Customer hasMany CustomerOrder`, `CustomerOrder hasMany CustomerOrderLine`, `CustomerOrderLine belongsTo Item`.

---

## Acceptance Criteria (Gherkin)

### US-12.1 — Add customer orders
#### Scenario: Clerk enters a store order
*   **Given** store `1234` is on route `R10` (Mon, Wed, Fri) with discount `0`
*   **When** I create an order for `1234` delivering Wednesday `2026-12-16` with SKU `240` qty `48`
*   **Then** the API returns `201` with status `DRAFT` and line total `136.80`

#### Scenario: Delivery date is not a route day
*   **When** I choose delivery date Tuesday `2026-12-15` for store `1234`
*   **Then** the API returns `400` with `{ "message": "Route R10 delivers Mon, Wed, Fri." }`

#### Scenario: Inactive item
*   **Given** SKU `4469` is inactive
*   **When** I add SKU `4469`
*   **Then** I see **"SKU 4469 is inactive and cannot be ordered."**

### US-12.2 — Update draft customer orders
#### Scenario: Clerk changes a quantity and submits
*   **Given** draft `CO-001001` has SKU `240` qty `48`
*   **When** I change qty to `72` and click **Submit**
*   **Then** the status is `SUBMITTED` and the order appears in the picking queue

#### Scenario: Submitted order is read-only
*   **Given** `CO-001001` is `SUBMITTED`
*   **When** I send `PUT /warehouse/customer-orders/:id/lines/:lineId`
*   **Then** the API returns `409` with `{ "message": "Only draft orders can be changed." }`

### US-12.3 — Delete or cancel customer orders
#### Scenario: Clerk deletes a draft
*   **When** I delete draft `CO-001002` and confirm
*   **Then** the API returns `204` and it is gone from the list

#### Scenario: Clerk cancels a submitted order
*   **When** I cancel `SUBMITTED` order `CO-001001` with reason `Store closed for holiday`
*   **Then** the status is `CANCELLED` and it is removed from the picking queue

#### Scenario: Order being picked cannot be cancelled
*   **Given** `CO-001003` is `PICKING`
*   **When** I cancel it
*   **Then** the API returns `409` with `{ "message": "Order is being picked and cannot be cancelled." }`

### US-12.4 — Apply customer discount
#### Scenario: Discount is applied to each line
*   **Given** store `2222` has discount `5` and SKU `240` costs `2.85`
*   **When** I add SKU `240` qty `24` to an order for `2222`
*   **Then** the net unit price is `2.71` and the line total is `65.04`

### US-12.5 — Receive customer orders electronically
#### Scenario: Store sends a valid order
*   **Given** store `1234` has electronic ordering enabled
*   **When** its system posts PO `JS-7781` with 3 valid lines and its API key
*   **Then** the API returns `201` with an order in `SUBMITTED` status and `source` `ELECTRONIC`

#### Scenario: Same PO sent twice
*   **Given** PO `JS-7781` was already received from store `1234`
*   **When** the same request is posted again
*   **Then** the API returns `200` with the existing order and no new order is created

#### Scenario: Order with an unknown SKU
*   **When** the store posts an order containing SKU `00000`
*   **Then** the API returns `422` with `{ "message": "Order rejected.", "badLines": [ { "sku": "00000", "reason": "Unknown SKU" } ] }`

#### Scenario: Invalid API key
*   **When** a request uses a wrong API key
*   **Then** the API returns `401` and nothing is saved

---

## Data Ownership & Isolation

| Rule | Requirement |
|---|---|
| **Office scope** | Orders where `warehouseId = req.user.warehouseId` (managers: all); others → `404`. |
| **Electronic scope** | The API key's customer is the only customer the request may order for; any `customerId` in the body is ignored. |
| **Price scope** | Prices and discounts are set by the server; client-sent prices are ignored. |
| **Roles** | Office endpoints: `MANAGER`, `INVENTORY_CLERK`. Electronic endpoint: API key only (no user session). |

## API Requirements

| Method | Endpoint | Auth | Roles | Purpose |
|---|---|---|---|---|
| `GET` | `/warehouse/customer-orders?status=&customerId=&deliveryDate=` | Yes | Office | List |
| `POST` | `/warehouse/customer-orders` | Yes | MANAGER, INVENTORY_CLERK | Create draft |
| `GET` / `PUT` / `DELETE` | `/warehouse/customer-orders/:id` | Yes | MANAGER, INVENTORY_CLERK | Read / update draft / delete draft |
| `POST` / `PUT` / `DELETE` | `/warehouse/customer-orders/:id/lines[/:lineId]` | Yes | MANAGER, INVENTORY_CLERK | Lines (draft only) |
| `POST` | `/warehouse/customer-orders/:id/submit` | Yes | MANAGER, INVENTORY_CLERK | Submit |
| `POST` | `/warehouse/customer-orders/:id/cancel` | Yes | MANAGER, INVENTORY_CLERK | `{ "reason": "..." }` |
| `POST` | `/warehouse/electronic-orders` | API key | Store system | Receive electronic order |

**Electronic order request:**
```json
{ "customerPoNumber": "JS-7781", "deliveryDate": "2026-12-16",
  "lines": [ { "sku": "240", "qty": 48 }, { "sku": "1976", "qty": 24 }, { "sku": "2298", "qty": 12 } ] }
```
**Response** (`201`):
```json
{ "orderNumber": "CO-001045", "status": "SUBMITTED", "source": "ELECTRONIC", "total": "239.40" }
```

## Screen Requirements

### [View: Store Orders] — route `customer-orders` · ![Customer orders](../docs/ui/feature-12/customer-order-list.png)
*   Path **Office → Stores → Store Orders**. Filters: status, store, delivery date, source.
*   Table: Order #, Store, Route, Delivery Date, Lines, Total, Source, Status; **+ New Order**.

### [View: Store Order Edit] — route `customer-order-edit` · ![Customer order edit](../docs/ui/feature-12/customer-order-edit.png)
*   Header: store picker (number or name), store PO, delivery date (only route days enabled), discount shown read-only.
*   Lines: **SKU** entry field (Enter adds line), Description, Qty, Unit Price, Disc %, Net Price, Line Total; delete icon.
*   Totals bar; buttons **Save Draft**, **Submit**, **Delete Draft** / **Cancel Order** by status.

---

## Definition of Done

*   [ ] FR-001 – FR-010 implemented; SC-001 – SC-004 met
*   [ ] Electronic endpoint rate-limited (60 requests/minute per key) and documented in `api.md`
*   [ ] Every Gherkin scenario has an automated test; `npm test` passes
*   [ ] Reference docs updated; merged to `dev` through a pull request

## Out of Scope

*   EDI 850 / X12 formats (JSON only in v1)
*   Credit checks and invoicing
*   Substitutions for out-of-stock items
