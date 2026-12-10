# Feature: Tax Rate Management

**Feature ID:** 4
**Branch pattern:** `feature/4-tax-rate-management`
**Status:** Draft
**Created:** 2026-12-10
**Author:** Amith Deepak
**Input:** The owner keeps a list of sales tax rates (for example city + state combined), marks one as the default, and retires rates that change, so invoices charge the right tax.
**Depends on:** [Feature 1](feature-1-user-auth-access-control.md)
**Related:** Used by [Feature 5](feature-5-customer-management.md), [Feature 7](feature-7-draft-invoices.md), [Feature 15](feature-15-reports-dashboard.md)

---

## User Stories

### US-4.1: Add tax rates
**As an** admin **I want to** add a named sales tax rate **so that** invoices can charge it.
**Priority:** P1

### US-4.2: Default rate
**As an** admin **I want to** mark one rate as the default **so that** new customers and invoices use it automatically.
**Priority:** P1

### US-4.3: Retire a rate
**As an** admin **I want to** deactivate a rate that is no longer used **so that** nobody picks it by mistake, while old invoices keep it.
**Priority:** P2

---

## Functional Requirements

- **FR-001**: A tax rate MUST have a unique `name` (up to 50 characters) and `ratePercent` from `0.000` to `20.000` with up to 3 decimals.
- **FR-002**: Exactly one active rate MUST be the default; setting a new default clears the old one in the same transaction.
- **FR-003**: A rate used on any finalized invoice MUST NOT be edited or deleted; it MAY be deactivated. To change a rate, add a new one and deactivate the old one.
- **FR-004**: An unused rate MAY be deleted.
- **FR-005**: The default rate MUST NOT be deactivated until another rate is made default.
- **FR-006**: Inactive rates MUST NOT appear in pickers for new customers or invoices.
- **FR-007**: `ADMIN` manages rates; `BILLING` and `VIEWER` can read them.

## Assumptions

- One combined rate applies to a whole invoice (no per-line jurisdictions).
- A `0%` rate named "No tax" may exist for out-of-state work.

## Edge Cases

- Rate `8.4375` (4 decimals) → `400` `"Rate can have at most 3 decimal places."`
- Rate `-1` or `25` → `400` `"Rate must be between 0 and 20 percent."`
- Duplicate name → `409` `"A tax rate with that name already exists."`
- Editing a rate used on invoice `INV-001042` → `409` `"Rate is used on invoices. Add a new rate instead."`

## Success Criteria

- **SC-001**: Tax on a test set of 200 invoices matches a hand-calculated spreadsheet to the cent.
- **SC-002**: Every Gherkin scenario has at least one automated test.

---

## Key Entities

- **Tax Rate**: a named sales tax percentage that an invoice can charge.

## Initial Data Model

### `tax_rates`
| Field | Type | Rules |
|---|---|---|
| `id` | INTEGER PK | |
| `name` | VARCHAR(50) | Required, unique |
| `ratePercent` | DECIMAL(6,3) | 0–20 |
| `isDefault` | BOOLEAN | Exactly one active default |
| `isActive` | BOOLEAN | Default `true` |

**Associations:** `TaxRate hasMany Customer` (default rate), `TaxRate hasMany Invoice`.

---

## Acceptance Criteria (Gherkin)

### US-4.1 — Add tax rates
#### Scenario: Admin adds a rate
*   **Given** I am signed in as `ADMIN`
*   **When** I add rate `Edmond OK` at `8.250` percent
*   **Then** the API returns `201` and `Edmond OK – 8.250%` appears in the list

#### Scenario: Rate out of range
*   **When** I add rate `Bad` at `25` percent
*   **Then** the API returns `400` with `{ "message": "Rate must be between 0 and 20 percent." }`

#### Scenario: Duplicate name
*   **Given** rate `Edmond OK` exists
*   **When** I add another rate named `Edmond OK`
*   **Then** the API returns `409` with `{ "message": "A tax rate with that name already exists." }`

### US-4.2 — Default rate
#### Scenario: Change the default
*   **Given** `Edmond OK` is the default
*   **When** I make `Oklahoma City` the default
*   **Then** `Oklahoma City` is the only default and new invoices use it

### US-4.3 — Retire a rate
#### Scenario: Used rate cannot be edited
*   **Given** `Edmond OK` is on finalized invoice `INV-001042`
*   **When** I change it to `8.500`
*   **Then** the API returns `409` with `{ "message": "Rate is used on invoices. Add a new rate instead." }`

#### Scenario: Deactivate an old rate
*   **Given** `Edmond OK (2025)` is not the default
*   **When** I deactivate it
*   **Then** it no longer appears in the invoice tax picker
*   **And** `INV-001042` still shows `Edmond OK (2025) 8.250%`

#### Scenario: Default cannot be deactivated
*   **Given** `Oklahoma City` is the default
*   **When** I deactivate it
*   **Then** the API returns `409` with `{ "message": "Choose another default rate first." }`

---

## Data Ownership & Isolation

| Rule | Requirement |
|---|---|
| **Read scope** | All signed-in users. |
| **Write scope** | `ADMIN` only. |
| **History** | Finalized invoices store `taxRatePercent` as well as `taxRateId`, so totals never change. |

## API Requirements

| Method | Endpoint | Auth | Roles | Purpose |
|---|---|---|---|---|
| `GET` | `/invoicing/tax-rates?active=` | Yes | All | List |
| `POST` | `/invoicing/tax-rates` | Yes | ADMIN | Add |
| `PUT` | `/invoicing/tax-rates/:id` | Yes | ADMIN | Edit unused rate, set default, deactivate |
| `DELETE` | `/invoicing/tax-rates/:id` | Yes | ADMIN | Delete unused rate |

## Screen Requirements

### [View: Tax Rates] — route `tax-rates` (ADMIN only; under Settings)
*   Table: Name, Rate %, Default (star), Active. **+ Add Rate** dialog with name and percent.
*   Row actions: **Make Default**, **Edit** (disabled with tooltip when used), **Deactivate**, **Delete** (unused only).

---

## Definition of Done

*   [ ] FR-001 – FR-007 implemented; SC-001 – SC-002 met
*   [ ] Every Gherkin scenario has an automated test; `npm test` passes
*   [ ] Merged to `dev` through a pull request

## Out of Scope

*   Automatic tax lookup by address
*   Multiple tax lines per invoice (state + city shown separately)
*   Filing tax returns
