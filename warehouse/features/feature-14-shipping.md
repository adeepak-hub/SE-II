# Feature: Shipping

**Feature ID:** 14
**Branch pattern:** `feature/14-shipping`
**Status:** Draft — requirements (design sections added on `design-final`)
**Created:** 2026-12-09
**Author:** Amith Deepak
**Input:** At the shipping door, the shipping clerk checks each picked order against what was picked, prints the Bill of Lading, and marks the order shipped (staged for its route's truck).
**Depends on:** [Feature 13](feature-13-picking.md), [Feature 2](feature-2-company-management.md) (BOL header), [Feature 8](feature-8-delivery-route-management.md)

---

## User Stories

### US-14.1: Confirm quantity picked
**As a** shipping clerk **I want to** check each line of a picked order (scan or count) and confirm the quantity going out **so that** the store is billed only for what ships.
**Priority:** P1

### US-14.2: Print BOL
**As a** shipping clerk **I want to** print a Bill of Lading listing what is shipped **so that** the driver and the store can sign for the delivery.
**Priority:** P1

### US-14.3: Update order status
**As a** dispatcher **I want** confirmed orders to become `SHIPPED` and appear on their route's load **so that** loading can begin.
**Priority:** P1

---

## Functional Requirements

- **FR-001**: The shipping queue lists `PICKED` orders in the clerk's warehouse, grouped by route and shipping door, in load order (Feature 8 FR-007).
- **FR-002**: For each line the clerk confirms `qtyShipped` (0..`qtyPicked`). Default is `qtyPicked`. If `qtyShipped < qtyPicked`, the clerk MUST choose a reason: `MISPICK` returns the difference to the item's pick slot with an `ADJUST` transaction; `DAMAGED` records the units as damaged and does not return them to inventory.
- **FR-003**: Confirming the order assigns a `bolNumber` (`BOL-` + 6 digits) and creates a `bills_of_lading` row with shipped date, route, and driver (route's assigned driver).
- **FR-004**: The BOL MUST show: Shipped To (store name, address, customer number), Shipped From (company name and address — Feature 2), Customer Number, Shipped Date, store P.O. Number, Driver, lines SKU / Description / Qty / Price (net) / Total, order total, delivery notes, and blank **Delivery Date** and **Received By** lines for signature.
- **FR-005**: BOL is produced as a PDF (`/bol.pdf`) and can be reprinted any time; each print increments `printCount`.
- **FR-006**: Confirming sets the order to `SHIPPED` with `shippedAt`, `shippedBy`. Shipped orders are read-only except for loading and delivery quantities.
- **FR-007**: An order whose every line ships 0 MUST NOT be shipped; the clerk is told to cancel through a manager.
- **FR-008**: `SHIPPING_CLERK` and `MANAGER` may ship.

## Assumptions

- Picked orders are staged at the route's shipping door (Feature 8).
- Prices on the BOL are the net prices frozen at order submit (Feature 12).

## Edge Cases

- Route has no driver assigned → BOL prints with **Driver: unassigned** and a warning; loading (Feature 15) sets the driver.
- Clerk enters ship qty greater than picked → `400` `"Cannot ship more than picked (48)."`
- Order not `PICKED` → `409` `"Order CO-001001 is not ready to ship."`
- Printer offline → PDF still opens for download; order status already saved.

## Success Criteria

- **SC-001**: BOL totals equal Σ(qtyShipped × netUnitPrice) for 100% of tested orders.
- **SC-002**: A clerk confirms and prints a 20-line order in under 2 minutes.
- **SC-003**: Every Gherkin scenario has at least one automated test.

---

## Key Entities

- **Bill of Lading (BOL)**: the shipping document for one store order that the store signs on delivery.
- **Shipped quantity**: the confirmed units leaving the warehouse per line.

## Initial Data Model

### `bills_of_lading`
| Field | Type | Rules |
|---|---|---|
| `id` | INTEGER PK | |
| `bolNumber` | VARCHAR(12) | Unique, generated |
| `customerOrderId` | INTEGER FK | Unique → `customer_orders.id` |
| `routeId` | INTEGER FK | → `routes.id` |
| `driverUserId` | INTEGER FK | → `users.id`, nullable |
| `shippedDate` | DATE | |
| `printCount` | INTEGER | Default 0 |
| `deliveredAt` / `receivedByName` | DATETIME / VARCHAR | Feature 16 |

Adds to `customer_orders`: `shippedAt`, `shippedBy`. Adds to `customer_order_lines`: `qtyShipped`, `shipDifferenceReason`.

---

## Acceptance Criteria (Gherkin)

### US-14.1 — Confirm quantity picked
#### Scenario: Clerk confirms a fully picked order
*   **Given** `CO-001001` is `PICKED` with SKU `240` picked `72`
*   **When** I open it at **Ship** and tap **Confirm All**
*   **Then** SKU `240` ship qty is `72`

#### Scenario: Clerk finds a damaged unit
*   **Given** SKU `1976` picked `24`
*   **When** I set ship qty `23` with reason `DAMAGED`
*   **Then** SKU `1976` ships `23`
*   **And** the 1 damaged unit is recorded on the line and is not returned to inventory

#### Scenario: Clerk returns a mis-picked unit
*   **Given** SKU `2298` picked `12`
*   **When** I set ship qty `10` with reason `MISPICK`
*   **Then** `+2` units are returned to the pick slot with an `ADJUST` transaction

#### Scenario: Ship more than picked
*   **When** I set ship qty `50` for a line picked `48`
*   **Then** I see **"Cannot ship more than picked (48)."**

### US-14.2 — Print BOL
#### Scenario: BOL prints with the required fields
*   **When** I confirm `CO-001001` and tap **Print BOL**
*   **Then** a PDF shows Shipped To `Joe's Stop and Run`, Shipped From `David's Wholesale`, Customer Number `1234`, Driver `Jack Smith`, each SKU line, and the total
*   **And** **Delivery Date** and **Received By** are blank lines

#### Scenario: Reprint
*   **Given** the BOL for `CO-001001` was printed once
*   **When** I tap **Reprint BOL**
*   **Then** the same BOL number prints and `printCount` is `2`

### US-14.3 — Update order status
#### Scenario: Order becomes shipped
*   **When** I confirm `CO-001001`
*   **Then** the status is `SHIPPED` and it appears on route `R10`'s load list

#### Scenario: Order not ready
*   **Given** `CO-001003` is `PICKING`
*   **When** I open it at **Ship**
*   **Then** I see **"Order CO-001003 is not ready to ship."**
