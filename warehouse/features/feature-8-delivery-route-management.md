# Feature: Delivery Route Management

**Feature ID:** 8
**Branch pattern:** `feature/8-delivery-route-management`
**Status:** Ready
**Created:** 2026-12-09
**Author:** Amith Deepak
**Input:** Office users add, update, and deactivate delivery routes, and assign each route a driver, a shipping door, delivery days, and an ordered list of stores.
**Depends on:** [Feature 3](feature-3-warehouse-management.md) (doors), [Feature 6](feature-6-customer-management.md) (stores), [Feature 7](feature-7-warehouse-worker-management.md) (drivers)
**Related:** Screens: [route-list.png](../docs/ui/feature-8/route-list.png), [route-edit.png](../docs/ui/feature-8/route-edit.png)

---

## User Stories

### US-8.1: Add routes
**As an** inventory clerk **I want to** add a route with a code, name, delivery days, departure time, and shipping door **so that** store orders can be grouped onto trucks.
**Priority:** P1

### US-8.2: Update routes
**As an** inventory clerk **I want to** change a route's name, days, time, or door **so that** the schedule matches operations.
**Priority:** P2

### US-8.3: Deactivate routes
**As an** inventory clerk **I want to** deactivate a route that is no longer run **so that** it is not used for new loads.
**Priority:** P3

### US-8.4: Assign routes
**As an** inventory clerk **I want to** assign stores to a route in delivery order and assign a driver **so that** trucks are loaded and delivered in the right sequence.
**Priority:** P1

---

## Functional Requirements

- **FR-001**: A route MUST have a `routeCode` unique within its warehouse, `name`, `warehouseId`, `deliveryDays` (one or more of Mon–Sat), `departureTime`, and a `shippingDoorId`.
- **FR-002**: The shipping door MUST be a `SHIPPING` door in the route's warehouse.
- **FR-003**: A store MUST belong to at most one route; assigning it to a new route removes it from the old one.
- **FR-004**: Stores on a route MUST have a unique `deliverySequence` 1..n with no gaps; reordering renumbers the rest.
- **FR-005**: A route MAY have one assigned driver; the user MUST be an active `DRIVER` in the same warehouse.
- **FR-006**: A route with a load in `LOADING` or `LOADED` status (Feature 15) MUST NOT be deactivated or have its stores reordered.
- **FR-007**: Truck **load order** is the reverse of delivery sequence (last stop loaded first); Feature 15 uses this rule.
- **FR-008**: `MANAGER` and `INVENTORY_CLERK` may maintain and assign routes; drivers may read their own route.

## Assumptions

- One truck runs one route per departure.
- Route optimization (shortest path) is done by the office staff, not the system.

## Edge Cases

- Door is a receiving door → `400` `"Choose a shipping door."`
- No delivery days selected → `400` `"Select at least one delivery day."`
- Driver from another warehouse → `400` `"Driver must work in this warehouse."`
- Removing a store with an order already on today's load → `409`.
- Two stores given the same sequence in one save → server renumbers in the order received and returns the final list.

## Success Criteria

- **SC-001**: Load order and delivery order are always exact reverses in tests.
- **SC-002**: A clerk can build a 12-stop route in under 5 minutes.
- **SC-003**: Every Gherkin scenario has at least one automated test.

---

## Key Entities

- **Route**: a scheduled truck run from one shipping door to an ordered list of stores.
- **Route Stop**: a store's position on a route (stored on the customer as `routeId` + `deliverySequence`).

## Initial Data Model

### `routes`
| Field | Type | Rules |
|---|---|---|
| `id` | INTEGER PK | |
| `warehouseId` | INTEGER FK | → `warehouses.id` |
| `routeCode` | VARCHAR(10) | Unique per warehouse |
| `name` | VARCHAR(60) | Required |
| `deliveryDays` | SET | `MON`–`SAT`, at least one |
| `departureTime` | TIME | Required |
| `shippingDoorId` | INTEGER FK | → `doors.id` (type `SHIPPING`) |
| `driverUserId` | INTEGER FK | → `users.id` (role `DRIVER`), nullable |
| `estimatedMinutes` | INTEGER | Optional drive time for planning |
| `isActive` | BOOLEAN | Default `true` |

`customers.routeId` and `customers.deliverySequence` (Feature 6) hold the stop list.

**Associations:** `Route hasMany Customer` (ordered by `deliverySequence`), `Route belongsTo Door`, `Route belongsTo User (driver)`.

---

## Acceptance Criteria (Gherkin)

### US-8.1 — Add routes
#### Scenario: Clerk adds a route
*   **Given** shipping door `S3` exists in `OKC1`
*   **When** I add route `R10` "North OKC" with days Mon, Wed, Fri, departure `06:00`, door `S3`
*   **Then** the API returns `201` and `R10` appears in the route list

#### Scenario: Route uses a receiving door
*   **Given** door `R1` is a `RECEIVING` door
*   **When** I add a route with door `R1`
*   **Then** the API returns `400` with `{ "message": "Choose a shipping door." }`

#### Scenario: Duplicate route code
*   **Given** route `R10` exists in `OKC1`
*   **When** I add route `R10` again in `OKC1`
*   **Then** the API returns `409` with `{ "message": "Route code already exists in this warehouse." }`

### US-8.2 — Update routes
#### Scenario: Clerk changes departure time
*   **When** I change `R10` departure to `05:30` and save
*   **Then** the route list shows `05:30`

### US-8.3 — Deactivate routes
#### Scenario: Route with a load in progress cannot be deactivated
*   **Given** `R10` has a load in `LOADING` status
*   **When** I deactivate `R10`
*   **Then** the API returns `409` with `{ "message": "Route has a load in progress." }`

### US-8.4 — Assign routes
#### Scenario: Clerk assigns stores in order
*   **Given** stores `1234`, `2222`, and `3333` have no route
*   **When** I add them to `R10` in that order and save
*   **Then** their stop numbers are `1`, `2`, `3`
*   **And** the load order is `3333`, `2222`, `1234`

#### Scenario: Moving a store to another route
*   **Given** store `2222` is stop 2 on `R10`
*   **When** I add `2222` to route `R20`
*   **Then** `2222` is removed from `R10` and `R10` stops are renumbered `1`, `2`

#### Scenario: Clerk assigns a driver
*   **Given** `Jack Smith` is an active `DRIVER` in `OKC1`
*   **When** I assign Jack to `R10`
*   **Then** Jack sees `R10` on his Truck menu

#### Scenario: Assigning a non-driver
*   **When** I assign a `WAREHOUSE_WORKER` as driver of `R10`
*   **Then** the API returns `400` with `{ "message": "Driver must be an active DRIVER in this warehouse." }`

---

## Data Ownership & Isolation

| Rule | Requirement |
|---|---|
| **Read scope** | Office roles: routes in their warehouse (managers: all). `DRIVER`: only routes where `driverUserId = req.user.id`. |
| **Write scope** | `MANAGER`, `INVENTORY_CLERK`. |
| **Cross-warehouse** | Route, door, or driver from another warehouse → `404` / `400` as above. |

## API Requirements

| Method | Endpoint | Auth | Roles | Purpose |
|---|---|---|---|---|
| `GET` | `/warehouse/routes?active=` | Yes | Office, DRIVER (own) | List routes |
| `POST` | `/warehouse/routes` | Yes | MANAGER, INVENTORY_CLERK | Add |
| `PUT` | `/warehouse/routes/:id` | Yes | MANAGER, INVENTORY_CLERK | Update / deactivate / assign driver |
| `GET` | `/warehouse/routes/:id/stops` | Yes | Office, DRIVER (own) | Ordered stores |
| `PUT` | `/warehouse/routes/:id/stops` | Yes | MANAGER, INVENTORY_CLERK | Replace stop list in order |

**Replace stops request / response** (`200`):
```json
{ "customerIds": [12, 18, 25] }
```
```json
{ "routeId": 3, "stops": [ { "sequence": 1, "customerNumber": "1234" }, { "sequence": 2, "customerNumber": "2222" },
  { "sequence": 3, "customerNumber": "3333" } ], "loadOrder": ["3333", "2222", "1234"] }
```

## Screen Requirements

### [View: Routes] — route `routes` · ![Route list](../docs/ui/feature-8/route-list.png)
*   Path **Office → Warehouse → Routes**. Table: Code, Name, Days, Departs, Door, Driver, Stops, Active; **+ Add Route**.

### [View: Route Edit] — route `route-edit` · ![Route edit](../docs/ui/feature-8/route-edit.png)
*   Details card: code, name, day chips, departure time, shipping door, driver.
*   **Stops** card: ordered table (Stop #, Store, City) with up/down arrows and remove icon; **+ Add Store** picker shows stores without a route first.
*   **Save**, **Cancel**, **Deactivate**.

---

## Definition of Done

*   [ ] FR-001 – FR-008 implemented; SC-001 – SC-003 met
*   [ ] Every Gherkin scenario has an automated test; `npm test` passes
*   [ ] Reference docs updated; merged to `dev` through a pull request

## Out of Scope

*   Map-based route optimization and GPS tracking
*   Multiple trucks per route per day
*   Driver hours-of-service tracking
