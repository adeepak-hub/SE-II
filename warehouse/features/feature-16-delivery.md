# Feature: Delivery

**Feature ID:** 16
**Branch pattern:** `feature/16-delivery`
**Status:** Draft — requirements (design sections added on `design-final`)
**Created:** 2026-12-09
**Author:** Amith Deepak
**Input:** On the road, the driver follows the route's delivery sequence, and at each store records the quantities the store received, who signed, and any differences, so the order becomes `DELIVERED` (use case "Receive Store Orders").
**Depends on:** [Feature 15](feature-15-load-truck.md)

---

## User Stories

### US-16.1: Sequence deliveries
**As a** driver **I want to** see my stops in delivery order with address and delivery notes **so that** I drive the route in the planned order.
**Priority:** P1

### US-16.2: Record items received
**As a** driver **I want to** record what the store accepted for each line, who received it, and the time **so that** billing and reports reflect what the store actually got.
**Priority:** P1

---

## Functional Requirements

- **FR-001**: For a `DEPARTED` load, stops are listed by the store's `deliverySequence` with store name, address, delivery notes, BOL number, and status (`PENDING`, `DELIVERED`, `SKIPPED`).
- **FR-002**: The driver MAY deliver out of sequence; the stop records its actual order (`actualSequence`).
- **FR-003**: Recording a delivery shows each BOL line with `qtyShipped`; the driver confirms `qtyDelivered` (0..qtyShipped, default qtyShipped). Lines with `qtyDelivered < qtyShipped` need a reason `REFUSED`, `DAMAGED`, or `MISSING`.
- **FR-004**: `receivedByName` (the store employee) is required; `deliveredAt` is set by the server.
- **FR-005**: Completing the stop sets the order to `DELIVERED` and copies `deliveredAt` / `receivedByName` to the BOL.
- **FR-006**: Refused units (`REFUSED`) come back on the truck; a `delivery_returns` row is created for the shipping clerk to restock (adjust to pick slot) when the truck returns.
- **FR-007**: A stop MAY be **Skipped** with a reason (e.g. store closed); the order returns to `SHIPPED` for a future load.
- **FR-008**: When every stop is `DELIVERED` or `SKIPPED`, the load becomes `COMPLETED` with `completedAt`.
- **FR-009**: Only the load's driver (or a `MANAGER`) may record deliveries.

## Assumptions

- Handhelds may lose signal; the delivery screen keeps unsent entries in memory and retries on reconnect (no offline database in v1).
- Signature capture is the typed name of the receiver (no drawn signature in v1).

## Edge Cases

- Driver enters delivered qty above shipped → `400` `"Cannot deliver more than shipped (72)."`
- Missing receiver name → **"Received by is required."**
- Stop already delivered → `409` `"Order CO-001001 was already delivered."`
- Network lost while saving → message **"Not sent — will retry when online."** and the stop stays pending until saved.

## Success Criteria

- **SC-001**: Each delivered order has `qtyDelivered` on 100% of lines and a receiver name (tested).
- **SC-002**: A driver records a 20-line stop in under 2 minutes.
- **SC-003**: Every Gherkin scenario has at least one automated test.

---

## Key Entities

- **Delivery Stop**: one store visit on a departed load.
- **Delivery Return**: units refused at a store that come back to the warehouse.

## Initial Data Model

### `delivery_stops`
| Field | Type | Rules |
|---|---|---|
| `id` | INTEGER PK | |
| `routeLoadId` | INTEGER FK | → `route_loads.id` |
| `customerOrderId` | INTEGER FK | Unique |
| `plannedSequence` / `actualSequence` | INTEGER | |
| `status` | ENUM | `PENDING`, `DELIVERED`, `SKIPPED` |
| `skipReason` | VARCHAR(255) | |
| `deliveredAt` | DATETIME | |
| `receivedByName` | VARCHAR(60) | Required when delivered |

### `delivery_returns`
| Field | Type | Rules |
|---|---|---|
| `id` | INTEGER PK | |
| `customerOrderLineId` | INTEGER FK | |
| `qty` | INTEGER | > 0 |
| `reason` | ENUM | `REFUSED`, `DAMAGED` |
| `restockedAt` / `restockedBy` | DATETIME / INTEGER FK | Set by shipping clerk |

Adds to `customer_order_lines`: `qtyDelivered`, `deliveryDifferenceReason`.

---

## Acceptance Criteria (Gherkin)

### US-16.1 — Sequence deliveries
#### Scenario: Driver sees stops in delivery order
*   **Given** my `R10` load is `DEPARTED` with stores `1234` (stop 1), `2222` (stop 2), `3333` (stop 3)
*   **When** I open **Truck → Deliver**
*   **Then** I see `1234`, `2222`, `3333` with addresses and delivery notes, all **Pending**

#### Scenario: Driver delivers out of order
*   **When** I complete stop `2222` before `1234`
*   **Then** `2222` has actual sequence `1` and `1234` is still pending

### US-16.2 — Record items received
#### Scenario: Store accepts everything
*   **Given** the BOL for `1234` ships SKU `240` qty `72`
*   **When** I tap **Accept All**, enter received by `Maria`, and tap **Complete Stop**
*   **Then** SKU `240` delivered qty is `72`
*   **And** the order status is `DELIVERED` and the BOL shows received by `Maria`

#### Scenario: Store refuses some units
*   **When** I set SKU `1976` delivered `20` of `23` with reason `REFUSED`
*   **Then** a delivery return of `3` units is created for restocking

#### Scenario: Missing receiver name
*   **When** I tap **Complete Stop** with **Received by** empty
*   **Then** I see **"Received by is required."**

#### Scenario: Deliver more than shipped
*   **When** I enter delivered `80` for a line shipped `72`
*   **Then** I see **"Cannot deliver more than shipped (72)."**

#### Scenario: Store is closed
*   **When** I tap **Skip Stop** on `3333` with reason `Store closed`
*   **Then** stop `3333` is **Skipped** and order `CO-001003` returns to `SHIPPED`

#### Scenario: Load completes
*   **Given** `1234` and `2222` are delivered and `3333` is skipped
*   **Then** the `R10` load status is `COMPLETED`
