# Feature: Picking

**Feature ID:** 13
**Branch pattern:** `feature/13-picking`
**Status:** Ready
**Created:** 2026-12-09
**Author:** Amith Deepak
**Input:** A warehouse worker selects a submitted store order, the system directs them slot by slot in walking order, the worker scans and records quantities picked, inventory is reduced, and the order becomes `PICKED`.
**Depends on:** [Feature 12](feature-12-customer-order-management.md), [Feature 11](feature-11-put-away.md) (inventory)
**Related:** [ADR-0004 Inventory ledger](../docs/adr/0004-inventory-transaction-ledger.md) · [ADR-0005 Order status workflow](../docs/adr/0005-order-status-state-machines.md) · Screens: [pick-select.png](../docs/ui/feature-13/pick-select.png), [pick-direct.png](../docs/ui/feature-13/pick-direct.png)

---

## User Stories

### US-13.1: Select orders for picking
**As a** warehouse worker **I want to** see submitted orders by route departure and delivery date and take the next one **so that** the earliest trucks are picked first.
**Priority:** P1

### US-13.2: Direct picking
**As a** warehouse worker **I want to** be sent to each pick slot in walking order with the quantity to pick **so that** I pick quickly without searching.
**Priority:** P1

### US-13.3: Record picked quantities
**As a** warehouse worker **I want to** scan the slot and item and enter how many I picked, including short picks **so that** the order shows what is really going to the store.
**Priority:** P1

### US-13.4: Update inventory quantities
**As an** inventory clerk **I want** each pick to reduce inventory in that location **so that** on-hand stays correct for ordering.
**Priority:** P1

### US-13.5: Update order status
**As a** shipping clerk **I want** orders to move to `PICKING` and then `PICKED` **so that** I know which orders are ready to ship.
**Priority:** P1

---

## Functional Requirements

- **FR-001**: The pick queue lists `SUBMITTED` orders in the worker's warehouse sorted by `deliveryDate`, then route `departureTime`, then route load order (Feature 8 FR-007 — last stop picked first), showing order #, store, route, lines, and `estimatedPickMinutes`.
- **FR-002**: **Start** sets `PICKING`, `pickedBy`, `pickStartedAt`. One worker per order; a second start returns `409`.
- **FR-003**: Pick tasks are built per line from the item's **pick slot**; if the slot holds less than needed, the remainder is directed from reserve bins holding the item (fewest locations first). Tasks are ordered by `walkSequence`.
- **FR-004**: Confirming a task requires scanning the location and the item (item or case UPC), then entering quantity picked (0..directed). Picking more than directed is not allowed.
- **FR-005**: Each confirmation reduces `inventory.quantity` and writes an `inventory_transactions` row type `PICK` (negative) referencing the order — in one DB transaction (ADR-0004). Inventory MUST NOT go below 0.
- **FR-006**: A short pick (picked < directed) requires a reason `NOT_FOUND`, `DAMAGED`, or `SHORT_IN_SLOT`; the line's `qtyPicked` is the sum confirmed. Short picks with reason `NOT_FOUND` create an inventory count request for that location (Feature 18).
- **FR-007**: When every task is confirmed, the order becomes `PICKED` with `pickCompletedAt` and shows in the shipping queue (Feature 14).
- **FR-008**: A manager MAY release a `PICKING` order back to `SUBMITTED`; units already picked stay picked (tasks resume where they stopped).
- **FR-009**: `WAREHOUSE_WORKER` and `MANAGER` may pick.

## Assumptions

- Each store order is picked by one worker onto one pallet/cart (no batch or zone picking in v1).
- Slot replenishment from reserve is done by directing the picker to reserve (FR-003), not by a separate replenishment task.

## Edge Cases

- Queue empty → **"No orders waiting to be picked."**
- Item has no stock anywhere → task created with 0 directed and automatically short `NOT_FOUND`.
- Slot scan mismatch → **"Wrong location. Go to C-N-15-1."**
- Item scan mismatch → **"This is SKU 1976, expected SKU 240."**
- Order cancelled in the office while `PICKING` → not allowed (Feature 12 FR-007).
- Database says 10 in slot but worker finds 6 → worker picks 6 with reason `SHORT_IN_SLOT`; count request created.

## Success Criteria

- **SC-001**: For every picked order, the sum of `PICK` transactions equals −(sum of `qtyPicked`) (tested).
- **SC-002**: Average pick rate of at least 60 lines per hour in a manual timed walkthrough.
- **SC-003**: Every Gherkin scenario has at least one automated test.

---

## Key Entities

- **Pick Task**: an instruction to take a quantity of an item from a location for an order line.
- **Short Pick**: a task confirmed for less than directed, with a reason.

## Initial Data Model

### `pick_tasks`
| Field | Type | Rules |
|---|---|---|
| `id` | INTEGER PK | |
| `customerOrderLineId` | INTEGER FK | → `customer_order_lines.id` |
| `locationId` | INTEGER FK | → `locations.id` |
| `qtyDirected` / `qtyPicked` | INTEGER | Units |
| `shortReason` | ENUM | `NOT_FOUND`, `DAMAGED`, `SHORT_IN_SLOT`, null |
| `sequence` | INTEGER | From `walkSequence` |
| `status` | ENUM | `OPEN`, `DONE` |
| `confirmedBy` / `confirmedAt` | INTEGER FK / DATETIME | |

Adds to `customer_orders`: `pickedBy`, `pickStartedAt`, `pickCompletedAt`. Uses `customer_order_lines.qtyPicked`, `inventory`, `inventory_transactions` (Feature 11).

---

## Acceptance Criteria (Gherkin)

### US-13.1 — Select orders for picking
#### Scenario: Worker starts the next order
*   **Given** `CO-001001` (route `R10`, departs 06:00) and `CO-001010` (route `R20`, departs 07:00) are `SUBMITTED` for the same delivery date
*   **When** I open **Pick**
*   **Then** `CO-001001` is first
*   **And** when I tap **Start**, its status is `PICKING`

#### Scenario: Order already started by someone else
*   **Given** another worker started `CO-001001`
*   **When** I start `CO-001001`
*   **Then** I see **"Order is already being picked."**

### US-13.2 — Direct picking
#### Scenario: Slot short, remainder from reserve
*   **Given** SKU `240` needs 72 units, slot `C-N-15-1` holds 48, reserve `C-N-15-2` holds 144
*   **When** tasks are built
*   **Then** I am sent to `C-N-15-1` for 48 and then `C-N-15-2` for 24

### US-13.3 — Record picked quantities
#### Scenario: Worker picks the full quantity
*   **Given** I am directed to `C-N-15-1` for 48 of SKU `240`
*   **When** I scan `C-N-15-1`, scan `613008733155`, and confirm `48`
*   **Then** the next task is shown

#### Scenario: Worker records a short pick
*   **Given** I am directed to `C-N-17-3` for 24 of SKU `5463`
*   **When** I confirm `18` with reason `SHORT_IN_SLOT`
*   **Then** the line shows picked `18` of `24`
*   **And** a count request is created for `C-N-17-3`

#### Scenario: Picking more than directed
*   **When** I enter `50` for a task directing `48`
*   **Then** I see **"You cannot pick more than 48."**

#### Scenario: Wrong item scanned
*   **When** I scan SKU `1976` while directed to SKU `240`
*   **Then** I see **"This is SKU 1976, expected SKU 240."** and nothing is recorded

### US-13.4 — Update inventory
#### Scenario: Inventory decreases on pick
*   **Given** `C-N-15-1` holds 48 units of SKU `240`
*   **When** I confirm 48 picked
*   **Then** `C-N-15-1` holds 0 units
*   **And** a `PICK` transaction of `-48` references `CO-001001`

### US-13.5 — Update order status
#### Scenario: Order becomes picked
*   **When** I confirm the last task of `CO-001001`
*   **Then** I see **"Order picked. Take it to shipping door S3."**
*   **And** the status is `PICKED`

---

## Data Ownership & Isolation

| Rule | Requirement |
|---|---|
| **Scope** | Orders, tasks, and inventory in `req.user.warehouseId` only (`404` otherwise). |
| **Assignment** | Only `pickedBy` (or a manager) may confirm tasks (`403`). |
| **Inventory writes** | Only through the ledger service (ADR-0004). |

## API Requirements

| Method | Endpoint | Auth | Roles | Purpose |
|---|---|---|---|---|
| `GET` | `/warehouse/picking/queue` | Yes | WAREHOUSE_WORKER, MANAGER | `SUBMITTED` orders in pick order |
| `POST` | `/warehouse/picking/:orderId/start` | Yes | WAREHOUSE_WORKER, MANAGER | Start; builds tasks |
| `GET` | `/warehouse/picking/:orderId/tasks/next` | Yes | WAREHOUSE_WORKER, MANAGER | Next open task |
| `POST` | `/warehouse/picking/tasks/:taskId/confirm` | Yes | WAREHOUSE_WORKER, MANAGER | `{ locationCode, itemCode, qty, shortReason? }` |
| `POST` | `/warehouse/picking/:orderId/release` | Yes | MANAGER | Back to `SUBMITTED` |

**Confirm response** (`200`):
```json
{ "taskId": 3301, "qtyPicked": 48, "nextTask": { "id": 3302, "location": "C-N-15-2", "sku": "240", "qty": 24 },
  "orderStatus": "PICKING" }
```

## Screen Requirements (handheld)

### [View: Pick — Select order] — route `floor-pick` · ![Pick select](../docs/ui/feature-13/pick-select.png)
*   Path **Warehouse Floor → Store Orders → Pick**. List of next orders (order #, store, route, lines, estimate); **Start** on the first.

### [View: Pick — Direct] — route `floor-pick-task` · ![Pick direct](../docs/ui/feature-13/pick-direct.png)
*   **GO TO C-N-15-1**, SKU, description, **Pick: 48**; fields **Scan location**, **Scan item**, **Qty picked**; **Short reason** appears when qty < directed.
*   **Confirm** button; progress "Line 4 of 12".

---

## Definition of Done

*   [ ] FR-001 – FR-009 implemented; SC-001 – SC-003 met
*   [ ] Every Gherkin scenario has an automated test; `npm test` passes
*   [ ] Reference docs updated; merged to `dev` through a pull request

## Out of Scope

*   Batch, wave, or zone picking
*   Pick-to-light and voice picking
*   Catch-weight items
