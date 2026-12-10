# Feature: Put-away

**Feature ID:** 11
**Branch pattern:** `feature/11-put-away`
**Status:** Ready
**Created:** 2026-12-09
**Author:** Amith Deepak
**Input:** A warehouse worker takes the next received supplier order, the system directs them location by location where to put each item, the worker scans the location and case and confirms cases put away, inventory is updated, and the order becomes `PUT_AWAY` (use case "Put Away Supplier Order").
**Depends on:** [Feature 10](feature-10-receiving.md), [Feature 3](feature-3-warehouse-management.md), [Feature 4](feature-4-item-catalog-management.md)
**Related:** [ADR-0005 Order status workflow](../docs/adr/0005-order-status-state-machines.md) · [ADR-0004 Inventory ledger](../docs/adr/0004-inventory-transaction-ledger.md) · Screens: [putaway-next-order.png](../docs/ui/feature-11/putaway-next-order.png), [putaway-direct.png](../docs/ui/feature-11/putaway-direct.png), [find-item.png](../docs/ui/feature-11/find-item.png), [find-empty-location.png](../docs/ui/feature-11/find-empty-location.png)

---

## User Stories

### US-11.1: Select order to put away
**As a** warehouse worker **I want** the system to show me the next received order with its door and estimated time, and let me accept or skip it **so that** received stock gets off the dock in order.
**Priority:** P1

### US-11.2: Direct put-away sequence
**As a** warehouse worker **I want** to be sent to one location at a time in walking order **so that** I put stock in the right place without searching.
**Priority:** P1

### US-11.3: Confirm put-away
**As a** warehouse worker **I want to** scan the location and the case and enter the cases I put there **so that** the system knows exactly where stock is.
**Priority:** P1

### US-11.4: Update inventory quantities
**As an** inventory clerk **I want** each confirmed put-away to add units to that location's inventory **so that** on-hand quantities are correct for ordering and picking.
**Priority:** P1

### US-11.5: Update order status
**As an** inventory clerk **I want** the order to move to `PUTTING_AWAY` when accepted and `PUT_AWAY` when finished **so that** I know when a delivery is fully stored.
**Priority:** P2

---

## Functional Requirements

- **FR-001**: The put-away queue lists `RECEIVED` orders in the worker's warehouse, oldest `receivedAt` first, showing PO, supplier, receiving door, cases, and estimated minutes.
- **FR-002**: **Accept** sets `PUTTING_AWAY` and `putAwayBy`; only one worker may hold an order. **Reject** skips to the next order without changing status.
- **FR-003**: Put-away tasks are built per line for `casesReceived − casesDamaged` cases: (1) fill the item's pick slot up to its `capacityCases`; (2) then reserve bins already holding the item; (3) then empty active reserve bins closest to the pick slot by `walkSequence`. A bin holds one item.
- **FR-004**: Tasks are shown in ascending `walkSequence`; the worker sees location, SKU, description, and cases to put.
- **FR-005**: Confirming a task requires scanning the **location** barcode (must match) and a **case** of the item (must match), then entering cases put (default = directed cases, 1..directed).
- **FR-006**: If fewer cases fit, the remaining cases get a new task using the same rule; the worker may also pick **Find empty location** and choose another empty bin.
- **FR-007**: Each confirmation adds `cases × caseQty` units to `inventory` for (item, location) and writes an `inventory_transactions` row type `PUTAWAY` (ADR-0004); it also adds to `casesPutAway` on the line.
- **FR-008**: When all lines are fully put away, the order becomes `PUT_AWAY` with `putAwayAt`, and the system shows **"Put-away complete."**
- **FR-009**: **Find item** (scan SKU/UPC) shows all locations holding the item; **Find empty location** lists empty active reserve bins nearest a chosen location.
- **FR-010**: `WAREHOUSE_WORKER` and `MANAGER` may put away; office roles may view status only.

## Assumptions

- Units per case come from the item's `caseQty` at put-away time.
- Location labels carry a barcode of the location code (e.g. `C-N-15-2`).

## Edge Cases

- Queue empty → **"No orders waiting for put-away."**
- Wrong location scanned → **"Wrong location. Go to C-N-15-2."** (no update).
- Wrong item scanned → **"This case is SKU 1976, expected SKU 240."**
- No empty reserve bin in the warehouse → task directs to **"Overflow — call supervisor"** and the order stays `PUTTING_AWAY`.
- Worker signs out mid-order → order stays `PUTTING_AWAY` assigned to them; a manager may **Release** it back to `RECEIVED` (remaining tasks only).
- Two workers accept the same order at once → the second gets `409` `"Order is already being put away."`

## Success Criteria

- **SC-001**: After put-away, sum of inventory units added equals (received − damaged) × caseQty for every line (tested).
- **SC-002**: 95% of tasks are confirmed in under 60 seconds in a manual walkthrough.
- **SC-003**: Every Gherkin scenario has at least one automated test.

---

## Key Entities

- **Inventory**: units of one item in one location.
- **Inventory Transaction**: an append-only record of every quantity change (put-away, pick, adjustment, count).
- **Put-away Task**: a directed instruction to place cases of an item in a location.

## Initial Data Model

### `inventory`
| Field | Type | Rules |
|---|---|---|
| `id` | INTEGER PK | |
| `itemId` | INTEGER FK | → `items.id` |
| `locationId` | INTEGER FK | → `locations.id` |
| `quantity` | INTEGER | Units, ≥ 0 (DB check) |
| Unique | (`locationId`) | One item per location |

### `inventory_transactions`
| Field | Type | Rules |
|---|---|---|
| `id` | INTEGER PK | |
| `itemId`, `locationId` | INTEGER FK | |
| `quantityChange` | INTEGER | + or − units |
| `type` | ENUM | `PUTAWAY`, `PICK`, `ADJUST`, `COUNT`, `MOVE` |
| `referenceType` / `referenceId` | VARCHAR / INTEGER | e.g. `SUPPLIER_ORDER` / 101 |
| `userId` | INTEGER FK | |
| `reason` | VARCHAR(255) | Optional |
| `createdAt` | DATETIME | |

### `putaway_tasks`
| Field | Type | Rules |
|---|---|---|
| `id` | INTEGER PK | |
| `supplierOrderLineId` | INTEGER FK | |
| `locationId` | INTEGER FK | Directed location |
| `casesDirected` / `casesConfirmed` | INTEGER | |
| `sequence` | INTEGER | From `walkSequence` |
| `status` | ENUM | `OPEN`, `DONE` |

Adds to `supplier_orders`: `putAwayBy`, `putAwayStartedAt`, `putAwayAt`.

---

## Acceptance Criteria (Gherkin)

### US-11.1 — Select order to put away
#### Scenario: Worker accepts the next order
*   **Given** `PO-000101` is `RECEIVED` at door `R1` with 52 cases and estimate 104 minutes
*   **When** I open **Put Away**
*   **Then** I see `PO-000101`, `Arizona`, door `R1`, `52 cases`, `~104 min`
*   **And** when I tap **Accept**, the status becomes `PUTTING_AWAY`

#### Scenario: Worker rejects an order
*   **Given** `PO-000101` and `PO-000102` are `RECEIVED`
*   **When** I tap **Skip** on `PO-000101`
*   **Then** I see `PO-000102` and `PO-000101` stays `RECEIVED`

#### Scenario: Order already taken
*   **Given** another worker accepted `PO-000101`
*   **When** I accept `PO-000101`
*   **Then** I see **"Order is already being put away."**

### US-11.2 — Direct put-away sequence
#### Scenario: Pick slot is filled first
*   **Given** SKU `240` received 10 cases, its pick slot `C-N-15-1` has room for 4 cases, and reserve bin `C-N-15-2` is empty
*   **When** tasks are built
*   **Then** task 1 is `C-N-15-1` for 4 cases and task 2 is `C-N-15-2` for 6 cases

### US-11.3 — Confirm put-away
#### Scenario: Worker confirms a task
*   **Given** I am directed to `C-N-15-2` for 6 cases of SKU `240`
*   **When** I scan `C-N-15-2`, scan case UPC `613008833155`, and confirm `6`
*   **Then** the next task is shown

#### Scenario: Worker scans the wrong location
*   **When** I scan `C-N-16-2` while directed to `C-N-15-2`
*   **Then** I see **"Wrong location. Go to C-N-15-2."** and nothing is updated

#### Scenario: Not all cases fit
*   **Given** I am directed to `C-N-15-2` for 6 cases
*   **When** I confirm only `4`
*   **Then** a new task for 2 cases is created at the next empty reserve bin

### US-11.4 — Update inventory quantities
#### Scenario: Inventory increases by units
*   **Given** `C-N-15-2` holds 0 units of SKU `240` (case qty 24)
*   **When** I confirm 6 cases there
*   **Then** `C-N-15-2` holds 144 units
*   **And** an inventory transaction `PUTAWAY` of `+144` references `PO-000101`

### US-11.5 — Update order status
#### Scenario: Put-away completes
*   **When** I confirm the last task of `PO-000101`
*   **Then** I see **"Put-away complete."**
*   **And** the status is `PUT_AWAY` with `putAwayAt` set

### Find options
#### Scenario: Worker finds empty locations
*   **Given** reserve bins `C-N-16-2` and `C-S-15-3` are empty
*   **When** I tap **Find empty location** near `C-N-15-2`
*   **Then** I see `C-N-16-2` before `C-S-15-3`

---

## Data Ownership & Isolation

| Rule | Requirement |
|---|---|
| **Scope** | Orders, tasks, locations, and inventory in `req.user.warehouseId` only (`404` otherwise). |
| **Assignment** | Only the worker in `putAwayBy` (or a manager) may confirm tasks for an order (`403`). |
| **Inventory writes** | Only through the inventory service that also writes the transaction (ADR-0004). |

## API Requirements

| Method | Endpoint | Auth | Roles | Purpose |
|---|---|---|---|---|
| `GET` | `/warehouse/putaway/next?skip=` | Yes | WAREHOUSE_WORKER, MANAGER | Next `RECEIVED` order |
| `POST` | `/warehouse/putaway/:orderId/accept` | Yes | WAREHOUSE_WORKER, MANAGER | Accept; builds tasks |
| `GET` | `/warehouse/putaway/:orderId/tasks/next` | Yes | WAREHOUSE_WORKER, MANAGER | Next open task |
| `POST` | `/warehouse/putaway/tasks/:taskId/confirm` | Yes | WAREHOUSE_WORKER, MANAGER | `{ locationCode, caseCode, cases }` |
| `POST` | `/warehouse/putaway/:orderId/release` | Yes | MANAGER | Release back to `RECEIVED` |
| `GET` | `/warehouse/locations/empty?near=C-N-15-2&limit=10` | Yes | Floor roles | Find empty location |
| `GET` | `/warehouse/items/lookup/:code` | Yes | Floor roles | Find item (Feature 4) |

**Confirm request / response** (`200`):
```json
{ "locationCode": "C-N-15-2", "caseCode": "613008833155", "cases": 6 }
```
```json
{ "taskId": 902, "status": "DONE", "inventory": { "location": "C-N-15-2", "sku": "240", "quantity": 144 },
  "nextTask": { "id": 903, "location": "C-N-16-1", "sku": "1976", "cases": 6 }, "orderStatus": "PUTTING_AWAY" }
```

## Screen Requirements (handheld)

### [View: Put Away — Next order] — route `floor-putaway` · ![Next order](../docs/ui/feature-11/putaway-next-order.png)
*   Card with PO, supplier, door, cases, estimate; buttons **Accept** and **Skip**.

### [View: Put Away — Direct] — route `floor-putaway-task` · ![Direct](../docs/ui/feature-11/putaway-direct.png)
*   Big location text **GO TO C-N-15-2**, SKU, description, **Cases: 6**; fields **Scan location**, **Scan case**, **Cases put away**; button **Confirm**.
*   Links **Find item** and **Find empty location**; progress "Task 3 of 14".

### [View: Find Item] · ![Find item](../docs/ui/feature-11/find-item.png) · [View: Find Empty Location] · ![Find empty](../docs/ui/feature-11/find-empty-location.png)

---

## Definition of Done

*   [ ] FR-001 – FR-010 implemented; SC-001 – SC-003 met
*   [ ] Inventory changes only via the ledger service (ADR-0004), in one DB transaction with the task update
*   [ ] Every Gherkin scenario has an automated test; `npm test` passes
*   [ ] Reference docs updated; merged to `dev` through a pull request

## Out of Scope

*   Moving stock between locations outside put-away (future "Move Inventory")
*   Pallet / license-plate tracking
*   Automatic slotting optimization
