# Feature: Product & Service Catalog

**Feature ID:** 6
**Branch pattern:** `feature/6-product-service-catalog`
**Status:** Draft
**Created:** 2026-12-10
**Author:** Amith Deepak
**Input:** Billing staff keep a list of the products and services the business sells, with a code, description, unit (each, hour, visit), price, and whether it is taxable, so invoice lines can be added by picking an item.
**Depends on:** [Feature 1](feature-1-user-auth-access-control.md)
**Related:** [Feature 7](feature-7-draft-invoices.md), [Feature 15](feature-15-reports-dashboard.md)

---

## User Stories

### US-6.1: Add items
**As a** billing clerk **I want to** add a product or service with a price and unit **so that** I can pick it on invoices.
**Priority:** P1

### US-6.2: Update prices
**As a** billing clerk **I want to** change an item's price **so that** new invoices use the current price without changing old invoices.
**Priority:** P1

### US-6.3: Taxable or not
**As a** billing clerk **I want to** mark each item taxable or non-taxable **so that** tax is only charged where it applies.
**Priority:** P1

### US-6.4: Deactivate items
**As a** billing clerk **I want to** deactivate items we no longer sell **so that** they stop showing in the picker.
**Priority:** P2

---

## Functional Requirements

- **FR-001**: An item MUST have `code` (unique, up to 20 characters), `name` (up to 100), `type` (`PRODUCT` or `SERVICE`), `unit` (`EACH`, `HOUR`, `VISIT`, `MONTH`, `SQFT`), and `unitPrice` (0.00–999,999.99).
- **FR-002**: `taxable` defaults to `true` for `PRODUCT` and `false` for `SERVICE`; the user can change it.
- **FR-003**: `description` (up to 500 characters) is copied onto the invoice line and can be edited there.
- **FR-004**: Price changes MUST NOT change lines already on invoices; invoice lines store their own price.
- **FR-005**: Items used on any invoice MUST NOT be deleted; they MAY be deactivated. Unused items MAY be deleted.
- **FR-006**: Inactive items MUST NOT appear in the invoice line picker; existing drafts that use them keep the line.
- **FR-007**: The picker MUST search code and name, show price and unit, and return results as the user types (debounced 300 ms).
- **FR-008**: `ADMIN` and `BILLING` write; `VIEWER` reads.

## Assumptions

- One price per item for all customers (no customer-specific price lists).
- Inventory quantities are not tracked; this is billing only.

## Edge Cases

- Duplicate code → `409` `"Item code already exists."`
- Negative price → `400` `"Unit price must be 0 or more."`
- Price with 3 decimals (`12.345`) → `400` `"Unit price can have at most 2 decimal places."`
- A `$0.00` item (for example "Free estimate") → allowed.

## Success Criteria

- **SC-001**: Changing an item's price changes 0 existing invoice lines in tests.
- **SC-002**: Picker returns matches in under 500 ms with 2,000 items.
- **SC-003**: Every Gherkin scenario has at least one automated test.

---

## Key Entities

- **Item**: a product or service the business sells, with a default price.

## Initial Data Model

### `items`
| Field | Type | Rules |
|---|---|---|
| `id` | INTEGER PK | |
| `code` | VARCHAR(20) | Required, unique |
| `name` | VARCHAR(100) | Required |
| `description` | VARCHAR(500) | Optional |
| `type` | ENUM(`PRODUCT`,`SERVICE`) | Required |
| `unit` | ENUM(`EACH`,`HOUR`,`VISIT`,`MONTH`,`SQFT`) | Required |
| `unitPrice` | DECIMAL(12,2) | 0–999,999.99 |
| `taxable` | BOOLEAN | See FR-002 |
| `isActive` | BOOLEAN | Default `true` |

**Associations:** `Item hasMany InvoiceLine` (nullable on the line, so custom lines are allowed).

---

## Acceptance Criteria (Gherkin)

### US-6.1 — Add items
#### Scenario: Clerk adds a service
*   **Given** I am signed in as `BILLING`
*   **When** I add code `MOW-S`, name `Lawn mowing – small yard`, type `SERVICE`, unit `VISIT`, price `45.00`
*   **Then** the API returns `201` and the item is non-taxable by default

#### Scenario: Duplicate code
*   **Given** item `MOW-S` exists
*   **When** I add another item with code `MOW-S`
*   **Then** the API returns `409` with `{ "message": "Item code already exists." }`

#### Scenario: Bad price
*   **When** I add an item with price `-5`
*   **Then** the API returns `400` with `{ "message": "Unit price must be 0 or more." }`

### US-6.2 — Update prices
#### Scenario: Price change does not touch old invoices
*   **Given** invoice `INV-001042` has a `MOW-S` line at `45.00`
*   **When** I change `MOW-S` to `50.00`
*   **Then** `INV-001042` still shows `45.00`
*   **And** a new invoice line for `MOW-S` defaults to `50.00`

### US-6.3 — Taxable or not
#### Scenario: Taxable product
*   **Given** item `MULCH` is a taxable `PRODUCT` at `4.50` per `EACH`
*   **When** I add 10 `MULCH` to an invoice with an 8.250% rate
*   **Then** the line total is `$45.00` and tax on it is `$3.71`

### US-6.4 — Deactivate items
#### Scenario: Used item cannot be deleted
*   **Given** `MOW-S` is on invoice `INV-001042`
*   **When** I delete `MOW-S`
*   **Then** the API returns `409` with `{ "message": "Item is used on invoices. Deactivate instead." }`

#### Scenario: Inactive item hidden from picker
*   **When** I deactivate `MOW-S` and search the line picker for `MOW`
*   **Then** `MOW-S` is not listed

---

## Data Ownership & Isolation

| Rule | Requirement |
|---|---|
| **Read scope** | All roles. |
| **Write scope** | `ADMIN`, `BILLING`. |
| **Price history** | Invoice lines keep the price, description, and taxable flag used at the time. |

## API Requirements

| Method | Endpoint | Auth | Roles | Purpose |
|---|---|---|---|---|
| `GET` | `/invoicing/items?search=&active=&type=` | Yes | All | List / picker search |
| `POST` | `/invoicing/items` | Yes | ADMIN, BILLING | Add |
| `PUT` | `/invoicing/items/:id` | Yes | ADMIN, BILLING | Update / deactivate |
| `DELETE` | `/invoicing/items/:id` | Yes | ADMIN, BILLING | Delete unused item |

## Screen Requirements

### [View: Products & Services] — route `items`
*   Filters: type, active. Table: Code, Name, Type, Unit, Price, Taxable, Active. **+ Add Item**.

### [Dialog: Add / Edit Item]
*   Code, name, description, type (radio), unit (select), price, taxable (switch). **Save**, **Cancel**.

---

## Definition of Done

*   [ ] FR-001 – FR-008 implemented; SC-001 – SC-003 met
*   [ ] Every Gherkin scenario has an automated test; `npm test` passes
*   [ ] Merged to `dev` through a pull request

## Out of Scope

*   Inventory counts and stock alerts
*   Customer-specific or quantity-break pricing
*   Product images
