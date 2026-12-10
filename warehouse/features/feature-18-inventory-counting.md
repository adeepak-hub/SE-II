# Feature: Inventory Counting

**Feature ID:** 18
**Branch pattern:** `feature/18-inventory-counting`
**Status:** Ready
**Created:** 2026-12-09
**Author:** Amith Deepak
**Input:** An inventory clerk starts a physical count for an aisle, warehouse workers count each location on handhelds, and the clerk reviews variances and posts adjustments to inventory (monthly count).
**Depends on:** [Feature 3](feature-3-warehouse-management.md), [Feature 11](feature-11-put-away.md) (inventory)
**Related:** [ADR-0004 Inventory ledger](../docs/adr/0004-inventory-transaction-ledger.md) · Screens: [count-start.png](../docs/ui/feature-18/count-start.png), [count-entry.png](../docs/ui/feature-18/count-entry.png), [count-review.png](../docs/ui/feature-18/count-review.png)

---

## User Stories

### US-18.1: Start an inventory count by aisle
**As an** inventory clerk **I want to** start a count for one aisle **so that** workers count those locations and the system freezes the expected quantities.
**Priority:** P1

### US-18.2: Record counted quantities
**As a** warehouse worker **I want to** go location by location, scan the location and item, and enter the quantity I counted **so that** the true quantity is captured.
**Priority:** P1

### US-18.3: Post count adjustments to inventory
**As an** inventory clerk **I want to** review the differences between counted and system quantities, recount large ones, and post the adjustments **so that** inventory matches what is on the shelves.
**Priority:** P1

---

## Functional Requirements

- **FR-001**: A count has a generated `countNumber` (`CNT-` + 5 digits), `warehouseId`, `aisle`, and status `OPEN → IN_PROGRESS → SUBMITTED → POSTED`, or `CANCELLED` before posting.
- **FR-002**: Starting a count creates one `count_lines` row per active location in the aisle with `systemQty` = inventory at that moment (0 for empty locations). Only one non-posted count per aisle may exist.
- **FR-003**: While a count is `OPEN` or `IN_PROGRESS`, put-away and picking in that aisle are still allowed; each `PUTAWAY`/`PICK` transaction in a counted location after the snapshot adjusts the line's `systemQty` so the variance stays correct.
- **FR-004**: Workers count in `walkSequence` order. Each entry requires scanning the location; if stock is present the worker scans the item and enters counted units (whole number ≥ 0). An empty location is confirmed with **Empty**.
- **FR-005**: An item found in a location the system thinks holds a different item records `foundItemId`; the variance posts as −system item and +found item.
- **FR-006**: When all lines have a count, the clerk **Submits**; lines with `|variance| > 10 units` or `> 5% of systemQty` are flagged for **Recount**. Recounts replace the counted quantity.
- **FR-007**: **Post** writes one `COUNT` inventory transaction per line with a non-zero variance (ADR-0004), sets inventory to the counted quantity, and sets `POSTED`, `postedBy`, `postedAt`. Posted counts are read-only.
- **FR-008**: Pick short-picks with reason `NOT_FOUND` (Feature 13 FR-006) create a single-location count automatically.
- **FR-009**: `MANAGER` and `INVENTORY_CLERK` start, review, cancel, and post; `WAREHOUSE_WORKER` and `MANAGER` record counts.

## Assumptions

- Counts are done monthly by aisle (slides: "Initiate Inventory Count — Every Month").
- Quantities are counted in units; workers may type cases × case qty on the handheld calculator field.

## Edge Cases

- Aisle has no locations → `400` `"Aisle Q has no locations."`
- Second count started for the same aisle → `409` `"Count CNT-00012 is already open for aisle C."`
- Negative or decimal count → **"Enter a whole number 0 or more."**
- Post with uncounted lines → `409` `"12 locations are not counted yet."`
- Posting would drive inventory negative (cannot happen — counted qty ≥ 0 replaces the value) → guarded by DB check.

## Success Criteria

- **SC-001**: After posting, inventory for every counted location equals the counted quantity (tested).
- **SC-002**: Σ(COUNT transactions) equals Σ(counted − system) for every posted count (tested).
- **SC-003**: Every Gherkin scenario has at least one automated test.

---

## Key Entities

- **Inventory Count**: a counting session for one aisle with a status.
- **Count Line**: one location's system quantity, counted quantity, and variance.

## Initial Data Model

### `inventory_counts`
| Field | Type | Rules |
|---|---|---|
| `id` | INTEGER PK | |
| `countNumber` | VARCHAR(10) | Unique, generated |
| `warehouseId` | INTEGER FK | |
| `aisle` | CHAR(1) | Null for single-location counts |
| `status` | ENUM | FR-001 |
| `reason` | ENUM | `MONTHLY`, `SHORT_PICK`, `AD_HOC` |
| `startedBy` / `postedBy` | INTEGER FK | |
| `startedAt` / `submittedAt` / `postedAt` | DATETIME | |

### `count_lines`
| Field | Type | Rules |
|---|---|---|
| `id` | INTEGER PK | |
| `countId` | INTEGER FK | Cascade |
| `locationId` | INTEGER FK | Unique per count |
| `itemId` / `foundItemId` | INTEGER FK | Nullable |
| `systemQty` | INTEGER | Snapshot, adjusted per FR-003 |
| `countedQty` | INTEGER | Null until counted |
| `variance` | INTEGER | `countedQty − systemQty` |
| `needsRecount` | BOOLEAN | FR-006 |
| `countedBy` / `countedAt` | INTEGER FK / DATETIME | |

---

## Acceptance Criteria (Gherkin)

### US-18.1 — Start a count
#### Scenario: Clerk starts a count for aisle C
*   **Given** aisle `C` in `OKC1` has 160 active locations
*   **When** I start a count for aisle `C`
*   **Then** count `CNT-00012` is `OPEN` with 160 lines and each line's system quantity is today's inventory

#### Scenario: Aisle already being counted
*   **Given** `CNT-00012` is `IN_PROGRESS` for aisle `C`
*   **When** I start another count for aisle `C`
*   **Then** the API returns `409` with `{ "message": "Count CNT-00012 is already open for aisle C." }`

### US-18.2 — Record counted quantities
#### Scenario: Worker counts a location
*   **Given** `C-N-15-2` shows SKU `240` with system quantity `144`
*   **When** I scan `C-N-15-2`, scan `613008833155`, and enter `140`
*   **Then** the line shows counted `140`, variance `-4`, and the next location is shown

#### Scenario: Worker confirms an empty location
*   **When** I scan `C-N-16-4` and tap **Empty**
*   **Then** the line shows counted `0`

#### Scenario: Invalid quantity
*   **When** I enter `-3`
*   **Then** I see **"Enter a whole number 0 or more."**

### US-18.3 — Post count adjustments
#### Scenario: Large variance needs a recount
*   **Given** `C-N-17-3` has system `120` and counted `60`
*   **When** I submit the count
*   **Then** `C-N-17-3` is flagged **Recount**

#### Scenario: Clerk posts the count
*   **Given** all lines are counted and no recounts are pending
*   **When** I click **Post Adjustments** and confirm
*   **Then** `C-N-15-2` inventory is `140` with a `COUNT` transaction of `-4`
*   **And** the count status is `POSTED`

#### Scenario: Post with uncounted lines
*   **Given** 12 lines have no count
*   **When** I click **Post Adjustments**
*   **Then** the API returns `409` with `{ "message": "12 locations are not counted yet." }`

---

## Data Ownership & Isolation

| Rule | Requirement |
|---|---|
| **Scope** | Counts, lines, and inventory in `req.user.warehouseId` (`404` otherwise). |
| **Roles** | See FR-009 (`403` otherwise). |
| **Inventory writes** | Posting only through the ledger service in one DB transaction (ADR-0004). |

## API Requirements

| Method | Endpoint | Auth | Roles | Purpose |
|---|---|---|---|---|
| `GET` | `/warehouse/counts?status=` | Yes | Office, WAREHOUSE_WORKER | List counts |
| `POST` | `/warehouse/counts` | Yes | MANAGER, INVENTORY_CLERK | `{ "aisle": "C" }` start |
| `GET` | `/warehouse/counts/:id/lines?needsRecount=` | Yes | Office, WAREHOUSE_WORKER | Lines |
| `GET` | `/warehouse/counts/:id/next` | Yes | WAREHOUSE_WORKER, MANAGER | Next uncounted location |
| `PUT` | `/warehouse/counts/:id/lines/:lineId` | Yes | WAREHOUSE_WORKER, MANAGER | `{ locationCode, itemCode?, countedQty }` |
| `POST` | `/warehouse/counts/:id/submit` | Yes | MANAGER, INVENTORY_CLERK | Flag recounts |
| `POST` | `/warehouse/counts/:id/post` | Yes | MANAGER, INVENTORY_CLERK | Post adjustments |
| `POST` | `/warehouse/counts/:id/cancel` | Yes | MANAGER, INVENTORY_CLERK | Cancel |

**Post response** (`200`):
```json
{ "countNumber": "CNT-00012", "status": "POSTED", "linesAdjusted": 7, "netUnits": -11 }
```

## Screen Requirements

### [View: Counts] — route `counts` · ![Count start](../docs/ui/feature-18/count-start.png)
*   Path **Office → Warehouse → Create Inventory Counts**. Table of counts (number, aisle, status, counted / total); **Start Count** dialog with aisle select.

### [View: Count — Entry (handheld)] — route `floor-count` · ![Count entry](../docs/ui/feature-18/count-entry.png)
*   Path **Warehouse Floor → Inventory → Count**. **GO TO C-N-15-2**, fields **Scan location**, **Scan item**, **Counted qty**; buttons **Save** and **Empty**. The system quantity is hidden from the worker (blind count).

### [View: Count — Review] — route `count-review` · ![Count review](../docs/ui/feature-18/count-review.png)
*   Table Location, SKU, System, Counted, Variance, Recount flag; filters **Variances only**; buttons **Submit**, **Post Adjustments**, **Cancel Count**.

---

## Definition of Done

*   [ ] FR-001 – FR-009 implemented; SC-001 – SC-003 met
*   [ ] Every Gherkin scenario has an automated test; `npm test` passes
*   [ ] Reference docs updated; merged to `dev` through a pull request

## Out of Scope

*   Cycle-count scheduling by ABC class
*   Expired-inventory checks and removal (slides list them monthly; planned as a later feature with lot/expiry tracking)
*   Financial valuation of adjustments
