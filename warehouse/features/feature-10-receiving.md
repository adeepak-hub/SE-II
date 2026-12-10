# Feature: Receiving

**Feature ID:** 10
**Branch pattern:** `feature/10-receiving`
**Status:** Draft — requirements (design sections added on `design-final`)
**Created:** 2026-12-09
**Author:** Amith Deepak
**Input:** When a supplier shipment arrives, a warehouse worker enters the PO number from the bill of lading and the receiving door, scans each case and enters quantities, reconciles differences against the order, and marks the order received (use case "Receive Supplier Order").
**Depends on:** [Feature 9](feature-9-supplier-order-management.md), [Feature 3](feature-3-warehouse-management.md) (doors)

---

## User Stories

### US-10.1: Receive order
**As a** warehouse worker **I want to** start receiving by entering the PO number and receiving door **so that** the system knows which shipment is at which door.
**Priority:** P1

### US-10.2: Enter quantity received on order
**As a** warehouse worker **I want to** scan each case barcode and enter the number of cases (default 1) **so that** the received quantity is recorded as I unload.
**Priority:** P1

### US-10.3: Reconcile order and received differences
**As a** warehouse worker **I want to** see every line where received does not match ordered and record a reason **so that** shortages, overages, and damage are known before stock is put away.
**Priority:** P1

### US-10.4: Update order status
**As an** inventory clerk **I want** the order status to change to `RECEIVING` and then `RECEIVED` automatically **so that** I can see which shipments have arrived and which are ready for put-away.
**Priority:** P1

---

## Functional Requirements

- **FR-001**: Receiving MAY start only for a `SUBMITTED` (or already `RECEIVING`) order in the worker's warehouse; starting sets `RECEIVING`, `receivingDoorId`, `receivingStartedAt`, and `receivedBy`.
- **FR-002**: The door MUST be a `RECEIVING` door in the same warehouse and MUST NOT be in use by another order in `RECEIVING` status.
- **FR-003**: A scan MAY be a case UPC or item UPC; the system finds the item on the order. Quantity defaults to `1` case; item-UPC scans are converted to cases only when the quantity is a whole number of cases, otherwise rejected.
- **FR-004**: Each scan adds to `casesReceived` on the line and writes a `receipt_scans` row (user, time, cases) so mistakes can be reversed with a negative scan.
- **FR-005**: Scanning an item not on the order MUST be rejected with the item description; the worker may record it as an **unordered item** line (cases received, cases ordered 0) for the clerk to review.
- **FR-006**: **Done** shows every line where `casesReceived ≠ casesOrdered`. Each difference MUST get a reason: `SHORT`, `OVER`, `DAMAGED`, `WRONG_ITEM`, or `NOT_SHIPPED`. Damaged cases are recorded in `casesDamaged` and are not put away.
- **FR-007**: When all differences have a reason, the worker confirms; the order becomes `RECEIVED` with `receivedAt`. Received stock is not yet in a storage location (it is "on dock") until put-away (Feature 11).
- **FR-008**: The system sets `estimatedPutAwayMinutes = 2 × total cases to put away` (rounded) for Feature 11.
- **FR-009**: `WAREHOUSE_WORKER` and `MANAGER` may receive.

## Assumptions

- The PO number on the supplier's bill of lading matches our `poNumber`.
- Handhelds have a barcode scanner that types the barcode followed by Enter.

## Edge Cases

- PO number not found or another warehouse's → `404` `"PO PO-000999 not found."`
- PO already `RECEIVED` → `409` `"PO-000101 has already been received."`
- PO is `DRAFT` or `CANCELLED` → `409` `"PO-000101 has not been submitted."`
- Door in use → `409` `"Door R1 is in use by PO-000100."`
- Scanner double-reads a case → worker enters `-1` to reverse.
- Two workers unload the same truck → both may scan into the same `RECEIVING` order; counts add up.

## Success Criteria

- **SC-001**: Recording a scanned case takes under 1 second on a handheld.
- **SC-002**: Every received order has 0 unexplained differences (all have a reason).
- **SC-003**: Every Gherkin scenario has at least one automated test.

---

## Key Entities

- **Receipt**: the act of receiving a supplier order at a door (fields on `supplier_orders`).
- **Receipt Scan**: one scan event that adds or removes received cases.
- **Receiving Difference**: a line where received ≠ ordered, with a reason.

## Initial Data Model

Adds to `supplier_orders`: `receivingDoorId`, `receivingStartedAt`, `receivedAt`, `receivedBy`.

Adds to `supplier_order_lines`:

| Field | Type | Rules |
|---|---|---|
| `casesReceived` | INTEGER | Sum of scans, ≥ 0 |
| `casesDamaged` | INTEGER | ≥ 0, ≤ casesReceived |
| `differenceReason` | ENUM | `SHORT`, `OVER`, `DAMAGED`, `WRONG_ITEM`, `NOT_SHIPPED`, null |
| `isUnordered` | BOOLEAN | Line added during receiving |

### `receipt_scans`
| Field | Type | Rules |
|---|---|---|
| `id` | INTEGER PK | |
| `supplierOrderLineId` | INTEGER FK | → `supplier_order_lines.id` |
| `cases` | INTEGER | Non-zero; negative reverses |
| `scannedCode` | VARCHAR(14) | The barcode read |
| `userId` | INTEGER FK | → `users.id` |
| `createdAt` | DATETIME | |

---

## Acceptance Criteria (Gherkin)

### US-10.1 — Receive order
#### Scenario: Worker starts receiving
*   **Given** `PO-000101` is `SUBMITTED` in `OKC1` and door `R1` is free
*   **When** I enter PO `PO-000101` and door `R1` and tap **Start**
*   **Then** the order status is `RECEIVING` at door `R1`
*   **And** I see the scan screen

#### Scenario: PO already received
*   **Given** `PO-000100` is `RECEIVED`
*   **When** I enter PO `PO-000100`
*   **Then** I see **"PO-000100 has already been received."**

#### Scenario: Door in use
*   **Given** door `R1` is in use by `PO-000100` in `RECEIVING`
*   **When** I start `PO-000101` at door `R1`
*   **Then** I see **"Door R1 is in use by PO-000100."**

### US-10.2 — Enter quantity received
#### Scenario: Worker scans a case
*   **Given** I am receiving `PO-000101`, which orders 10 cases of SKU `240`
*   **When** I scan case UPC `613008833155` and accept quantity `1`
*   **Then** SKU `240` shows `1 of 10` cases received

#### Scenario: Worker enters several cases at once
*   **When** I scan `613008833155` and enter quantity `9`
*   **Then** SKU `240` shows `10 of 10` received

#### Scenario: Scanned item is not on the order
*   **When** I scan the case UPC of SKU `1976`, which is not on `PO-000101`
*   **Then** I see **"SKU 1976 Arizona Iced Tea With Lemon is not on this order."**
*   **And** I can tap **Add as unordered**

#### Scenario: Worker reverses a double scan
*   **Given** SKU `240` shows `11 of 10`
*   **When** I scan `613008833155` and enter `-1`
*   **Then** SKU `240` shows `10 of 10`

### US-10.3 — Reconcile differences
#### Scenario: Worker records a shortage
*   **Given** SKU `1976` ordered 6 cases and 4 were received
*   **When** I tap **Done**
*   **Then** I see SKU `1976` with ordered `6`, received `4`, difference `-2`
*   **And** I must choose a reason before I can **Confirm Receipt**

#### Scenario: Confirm without reasons
*   **Given** a difference line has no reason
*   **When** I tap **Confirm Receipt**
*   **Then** I see **"Choose a reason for every difference."** and the order stays `RECEIVING`

### US-10.4 — Update order status
#### Scenario: Order becomes received
*   **Given** every difference on `PO-000101` has a reason
*   **When** I tap **Confirm Receipt**
*   **Then** the status is `RECEIVED` with `receivedAt` set
*   **And** the order appears first in the put-away queue (Feature 11)
*   **And** door `R1` is free
