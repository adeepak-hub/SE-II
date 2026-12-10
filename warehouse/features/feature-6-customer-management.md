# Feature: Customer Management

**Feature ID:** 6
**Branch pattern:** `feature/6-customer-management`
**Status:** Ready
**Created:** 2026-12-09
**Author:** Amith Deepak
**Input:** Office users add, update, and deactivate customers — the stores the wholesaler ships to — with address, contact, discount percent, and electronic ordering access.
**Depends on:** [Feature 1](feature-1-user-auth-access-control.md)
**Related:** Customer Order Form · Bill of Lading · Screens: [customer-list.png](../docs/ui/feature-6/customer-list.png), [customer-edit.png](../docs/ui/feature-6/customer-edit.png)

---

## User Stories

### US-6.1: Add customers
**As an** inventory clerk **I want to** add a store with its customer number, name, delivery address, and contact **so that** we can take and deliver its orders.
**Priority:** P1

### US-6.2: Update customers
**As an** inventory clerk **I want to** update a store's address, contact, delivery notes, or discount **so that** orders and deliveries use current information.
**Priority:** P1

### US-6.3: Deactivate customers
**As an** inventory clerk **I want to** deactivate a store that closed **so that** no new orders are taken while history is kept.
**Priority:** P2

---

## Functional Requirements

- **FR-001**: A customer MUST have a unique `customerNumber` (digits, 1–10), `name`, delivery `address1`, `city`, `state`, `zip`, and `phone`.
- **FR-002**: `discountPercent` MUST be between `0` and `25` (two decimals); it is applied to order prices in Feature 12.
- **FR-003**: `deliveryNotes` (e.g. "Back door, before 9 am") MAY be stored and MUST print on the bill of lading and show on the driver's stop.
- **FR-004**: A customer MAY be enabled for electronic ordering; enabling it generates an API key shown **once**; only its hash is stored. Regenerating replaces the old key.
- **FR-005**: Customers MUST NOT be deleted; they MAY be deactivated. A customer with orders in `SUBMITTED`, `PICKING`, `PICKED`, `SHIPPED`, or `LOADED` status MUST NOT be deactivated.
- **FR-006**: Inactive customers MUST NOT appear in order entry and their electronic key MUST stop working.
- **FR-007**: Route and delivery sequence are assigned in [Feature 8](feature-8-delivery-route-management.md); the customer screen shows them read-only.
- **FR-008**: `MANAGER` and `INVENTORY_CLERK` may add, update, and deactivate customers.

## Assumptions

- "Customer" and "store" mean the same thing (the slides call them Stores).
- Each store has one delivery address; billing is outside this system.

## Edge Cases

- Duplicate customer number → `409` `"Customer number already exists."`
- Discount `30` → `400` `"Discount must be between 0 and 25 percent."`
- Deactivating a store with an order on today's truck → `409` with the order number.
- Lost electronic key → manager regenerates; the old key immediately returns `401`.

## Success Criteria

- **SC-001**: A clerk adds a new store in under 2 minutes.
- **SC-002**: Electronic keys are never stored or logged in plain text (verified by test).
- **SC-003**: Every Gherkin scenario has at least one automated test.

---

## Key Entities

- **Customer (Store)**: a retail store that orders from the wholesaler and receives deliveries.
- **Electronic Order Key**: a secret that lets a store's system send orders to the API (Feature 12).

## Initial Data Model

### `customers`
| Field | Type | Rules |
|---|---|---|
| `id` | INTEGER PK | |
| `customerNumber` | VARCHAR(10) | Required, unique |
| `name` | VARCHAR(100) | Required |
| `address1`, `address2`, `city`, `state`, `zip` | VARCHAR | Delivery address |
| `phone`, `contactName`, `email` | VARCHAR | `phone` required |
| `discountPercent` | DECIMAL(5,2) | 0–25, default 0 |
| `deliveryNotes` | VARCHAR(255) | Optional |
| `routeId` | INTEGER FK | → `routes.id`, set in Feature 8 |
| `deliverySequence` | INTEGER | Set in Feature 8 |
| `electronicOrdering` | BOOLEAN | Default `false` |
| `apiKeyHash` | VARCHAR(100) | bcrypt hash; never returned |
| `isActive` | BOOLEAN | Default `true` |

**Associations:** `Customer belongsTo Route`, `Customer hasMany CustomerOrder`.

---

## Acceptance Criteria (Gherkin)

### US-6.1 — Add customers
#### Scenario: Clerk adds a store
*   **Given** I am signed in as an `INVENTORY_CLERK`
*   **When** I add customer `1234` named `Joe's Stop and Run` at `567 Any Street, Anytown, OK 11111`
*   **Then** the API returns `201` and `Joe's Stop and Run` appears in the customer list

#### Scenario: Duplicate customer number
*   **Given** customer `1234` exists
*   **When** I add another customer `1234`
*   **Then** the API returns `409` with `{ "message": "Customer number already exists." }`

#### Scenario: Missing delivery address
*   **When** I save a new customer without **Address 1**
*   **Then** I see **"Delivery address is required."**

### US-6.2 — Update customers
#### Scenario: Clerk sets a discount
*   **Given** customer `1234` has discount `0`
*   **When** I set discount `5` and save
*   **Then** new orders for `1234` apply a 5% discount (Feature 12)

#### Scenario: Discount too high
*   **When** I set discount `30`
*   **Then** the API returns `400` with `{ "message": "Discount must be between 0 and 25 percent." }`

#### Scenario: Clerk enables electronic ordering
*   **When** I turn on **Electronic Ordering** for `1234` and click **Generate Key**
*   **Then** the key is shown once with **"Copy this key now. It will not be shown again."**
*   **And** only a hash of the key is saved

### US-6.3 — Deactivate customers
#### Scenario: Clerk deactivates a closed store
*   **Given** customer `5555` has no open orders
*   **When** I click **Deactivate**
*   **Then** `5555` shows **Inactive** and cannot be chosen in order entry

#### Scenario: Store with an order in progress cannot be deactivated
*   **Given** customer `1234` has order `CO-1001` in `PICKING`
*   **When** I deactivate `1234`
*   **Then** the API returns `409` with `{ "message": "Customer has open orders (CO-1001) and cannot be deactivated." }`

---

## Data Ownership & Isolation

| Rule | Requirement |
|---|---|
| **Read scope** | Office roles read all customers; drivers see only customers on their assigned route stops (Feature 16). |
| **Write scope** | `MANAGER`, `INVENTORY_CLERK`. |
| **Key scope** | An electronic key can only create orders for its own customer (Feature 12). |

## API Requirements

| Method | Endpoint | Auth | Roles | Purpose |
|---|---|---|---|---|
| `GET` | `/warehouse/customers?search=&routeId=&active=` | Yes | Office | List |
| `GET` | `/warehouse/customers/:id` | Yes | Office | Detail |
| `POST` | `/warehouse/customers` | Yes | MANAGER, INVENTORY_CLERK | Add |
| `PUT` | `/warehouse/customers/:id` | Yes | MANAGER, INVENTORY_CLERK | Update / deactivate |
| `POST` | `/warehouse/customers/:id/api-key` | Yes | MANAGER, INVENTORY_CLERK | Generate or replace key |

**Generate key response** (`201`) — the only time the key is returned:
```json
{ "customerId": 12, "apiKey": "wk_live_9f3c1e7a2b..." }
```

## Screen Requirements

### [View: Customers] — route `customers` · ![Customer list](../docs/ui/feature-6/customer-list.png)
*   Path **Office → Stores → Store Info**. Table: Number, Name, City, Phone, Route, Discount %, Active.
*   Search and Route filter; **+ Add Store**; empty state **"No stores yet."**

### [View: Customer Edit] — route `customer-edit` · ![Customer edit](../docs/ui/feature-6/customer-edit.png)
*   Fields: Customer Number, Name, Address 1/2, City, State, ZIP, Contact, Phone, Email, Discount %, Delivery Notes.
*   Read-only Route and Stop #; **Electronic Ordering** switch with **Generate Key**.
*   **Save**, **Cancel**, **Deactivate**.

---

## Definition of Done

*   [ ] FR-001 – FR-008 implemented; SC-001 – SC-003 met
*   [ ] Every Gherkin scenario has an automated test; `npm test` passes
*   [ ] Reference docs updated; merged to `dev` through a pull request

## Out of Scope

*   Credit limits, invoicing, and payments
*   Multiple delivery addresses per store
*   Store self-service web portal
