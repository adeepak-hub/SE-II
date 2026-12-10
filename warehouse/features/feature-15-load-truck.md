# Feature: Load Truck

**Feature ID:** 15
**Branch pattern:** `feature/15-load-truck`
**Status:** Ready
**Created:** 2026-12-09
**Author:** Amith Deepak
**Input:** Before departure, the driver (or shipping clerk) opens the route's load, confirms which shipped orders are on it, scans each order onto the truck in reverse delivery order, and the orders become `LOADED`.
**Depends on:** [Feature 14](feature-14-shipping.md), [Feature 8](feature-8-delivery-route-management.md)
**Related:** [ADR-0005 Order status workflow](../docs/adr/0005-order-status-state-machines.md) · [ADR-0006 Handheld screens](../docs/adr/0006-responsive-spa-for-handhelds.md) · Screens: [load-route.png](../docs/ui/feature-15/load-route.png), [load-scan.png](../docs/ui/feature-15/load-scan.png)

---

## User Stories

### US-15.1: Confirm orders on route
**As a** driver **I want to** see the shipped orders for my route today, in load order, and confirm the list **so that** nothing is missed or added by mistake.
**Priority:** P1

### US-15.2: Load truck
**As a** driver **I want to** scan each order's BOL barcode as it goes on the truck **so that** the system knows each order is loaded in the right sequence.
**Priority:** P1

### US-15.3: Update order status
**As a** dispatcher **I want** loaded orders to become `LOADED` and the load to be marked departed **so that** I can see which trucks are on the road.
**Priority:** P1

---

## Functional Requirements

- **FR-001**: A **route load** is created per route and delivery date when the first order on it is shipped (Feature 14). It has status `OPEN → LOADING → LOADED → DEPARTED → COMPLETED`.
- **FR-002**: The load list shows `SHIPPED` orders whose `routeId` and `deliveryDate` match, in **load order** (reverse of store delivery sequence), with BOL number, store, and line count.
- **FR-003**: **Confirm orders** sets the load to `LOADING`, records `driverUserId` (the signed-in driver, or the route driver when a shipping clerk loads), and locks the order list; orders shipped later go to a new load unless the clerk adds them while `LOADING`.
- **FR-004**: Scanning a BOL number marks that order `LOADED` with `loadedAt` and `loadSequence`. Scanning out of load order shows a warning but is allowed after the user taps **Load anyway**.
- **FR-005**: A BOL from another route or date MUST be rejected.
- **FR-006**: When every order is loaded, the user taps **Depart**; the load becomes `DEPARTED` with `departedAt` and delivery (Feature 16) starts.
- **FR-007**: An order may be removed from a `LOADING` load (e.g. no room); it returns to `SHIPPED` and must be re-loaded on a later load.
- **FR-008**: `DRIVER` (own route) and `SHIPPING_CLERK`, `MANAGER` may load; only `DRIVER` or `MANAGER` may **Depart**.

## Assumptions

- Each BOL printout carries a Code 128 barcode of the BOL number.
- One load per route per delivery date (Feature 8 assumption: one truck per route).

## Edge Cases

- No shipped orders for the route today → **"No orders to load for R10 today."**
- Driver opens a route not assigned to them → `404`.
- Same BOL scanned twice → **"BOL-000412 is already loaded."** (no change).
- Depart with orders not loaded → `409` `"2 orders are not loaded. Load or remove them first."`

## Success Criteria

- **SC-001**: 100% of orders on a departed load are `LOADED` (tested).
- **SC-002**: Out-of-order scans are flagged every time in tests.
- **SC-003**: Every Gherkin scenario has at least one automated test.

---

## Key Entities

- **Route Load**: one truck trip for a route on a delivery date, holding the orders loaded on it.
- **Load Sequence**: the order in which BOLs were scanned onto the truck.

## Initial Data Model

### `route_loads`
| Field | Type | Rules |
|---|---|---|
| `id` | INTEGER PK | |
| `routeId` | INTEGER FK | → `routes.id` |
| `deliveryDate` | DATE | Unique with `routeId` |
| `status` | ENUM | `OPEN`, `LOADING`, `LOADED`, `DEPARTED`, `COMPLETED` |
| `driverUserId` | INTEGER FK | → `users.id` |
| `loadingStartedAt` / `departedAt` / `completedAt` | DATETIME | |

Adds to `customer_orders`: `routeLoadId`, `loadSequence`, `loadedAt`.

**Associations:** `Route hasMany RouteLoad`, `RouteLoad hasMany CustomerOrder`.

---

## Acceptance Criteria (Gherkin)

### US-15.1 — Confirm orders on route
#### Scenario: Driver sees today's load in load order
*   **Given** I am the `DRIVER` for route `R10` and stores `1234` (stop 1), `2222` (stop 2), `3333` (stop 3) have `SHIPPED` orders for today
*   **When** I open **Truck → Load**
*   **Then** I see the orders for `3333`, `2222`, `1234` in that order
*   **And** when I tap **Confirm Orders**, the load status is `LOADING`

#### Scenario: Nothing to load
*   **Given** route `R20` has no shipped orders today
*   **When** I open its load
*   **Then** I see **"No orders to load for R20 today."**

### US-15.2 — Load truck
#### Scenario: Driver scans a BOL
*   **When** I scan `BOL-000415` for store `3333`
*   **Then** that order shows **Loaded** with load sequence `1`

#### Scenario: Out-of-order scan
*   **Given** `3333` is not loaded yet
*   **When** I scan the BOL for `1234`
*   **Then** I see **"Out of order: 1234 is delivered first and should be loaded last."** with **Load anyway** and **Cancel**

#### Scenario: BOL from another route
*   **When** I scan a BOL for route `R20`
*   **Then** I see **"BOL-000430 is not on this load."** and nothing changes

### US-15.3 — Update order status
#### Scenario: Truck departs
*   **Given** all 3 orders on the `R10` load are `LOADED`
*   **When** I tap **Depart**
*   **Then** the load status is `DEPARTED` and the orders appear on my delivery stops

#### Scenario: Depart with unloaded orders
*   **Given** 2 orders on the load are still `SHIPPED`
*   **When** I tap **Depart**
*   **Then** the API returns `409` with `{ "message": "2 orders are not loaded. Load or remove them first." }`

---

## Data Ownership & Isolation

| Rule | Requirement |
|---|---|
| **Driver scope** | Drivers see only loads where the route's `driverUserId` or the load's `driverUserId` is `req.user.id`; others → `404`. |
| **Warehouse scope** | Shipping clerks and managers see loads in their warehouse. |
| **Roles** | See FR-008; others `403`. |

## API Requirements

| Method | Endpoint | Auth | Roles | Purpose |
|---|---|---|---|---|
| `GET` | `/warehouse/loads?date=` | Yes | DRIVER (own), SHIPPING_CLERK, MANAGER | Loads for a date |
| `GET` | `/warehouse/loads/:loadId` | Yes | same | Orders in load order |
| `POST` | `/warehouse/loads/:loadId/confirm` | Yes | same | Start `LOADING` |
| `POST` | `/warehouse/loads/:loadId/scan` | Yes | same | `{ bolNumber, force? }` |
| `DELETE` | `/warehouse/loads/:loadId/orders/:orderId` | Yes | SHIPPING_CLERK, MANAGER | Remove order from load |
| `POST` | `/warehouse/loads/:loadId/depart` | Yes | DRIVER (own), MANAGER | Depart |

**Scan response** (`200`):
```json
{ "orderNumber": "CO-001003", "customer": "3333", "status": "LOADED", "loadSequence": 1,
  "outOfOrder": false, "remaining": 2 }
```

## Screen Requirements (handheld)

### [View: Load — Route] — route `truck-load` · ![Load route](../docs/ui/feature-15/load-route.png)
*   Path **Truck → Load**. Route and date header; list of orders in load order with status chips; **Confirm Orders**.

### [View: Load — Scan] — route `truck-load-scan` · ![Load scan](../docs/ui/feature-15/load-scan.png)
*   **Scan BOL** field, next expected store highlighted, loaded count "1 of 3"; **Depart** enabled when all loaded.

---

## Definition of Done

*   [ ] FR-001 – FR-008 implemented; SC-001 – SC-003 met
*   [ ] Every Gherkin scenario has an automated test; `npm test` passes
*   [ ] Reference docs updated; merged to `dev` through a pull request

## Out of Scope

*   Truck capacity and weight planning
*   Trailer temperature logging
*   Multi-route loads
