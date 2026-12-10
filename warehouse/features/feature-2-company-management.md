# Feature: Company Management

**Feature ID:** 2
**Branch pattern:** `feature/2-company-management`
**Status:** Ready
**Created:** 2026-12-09
**Author:** Amith Deepak
**Input:** The manager keeps the wholesaler's company information (name, address, phone, logo text) that prints on supplier orders and bills of lading.
**Depends on:** [Feature 1 — User Authentication & Access Control](feature-1-user-auth-access-control.md)
**Related:** [ADR-0003 MySQL](../docs/adr/0003-mysql-relational-database.md) · Screen: [company-info.png](../docs/ui/feature-2/company-info.png)

---

## User Stories

### US-2.1: View company information
**As an** office user **I want to** see the company name, address, and contact details **so that** I can confirm what prints on our documents.
**Priority:** P2 · **Independent test:** Company Info page shows the single company record.

### US-2.2: Update company information
**As the** warehouse manager **I want to** update the company name, address, phone, and email **so that** supplier orders and bills of lading show current details.
**Priority:** P1 · **Independent test:** Save a new phone number; the next printed BOL shows it.

---

## Functional Requirements

- **FR-001**: The system MUST hold exactly **one** company record, created by the seed script; there is no create or delete.
- **FR-002**: Company fields: `name`, `address1`, `address2`, `city`, `state`, `zip`, `phone`, `email`.
- **FR-003**: `name`, `address1`, `city`, `state`, `zip`, `phone` are required; `state` MUST be a 2-letter US code; `zip` MUST be 5 digits or ZIP+4.
- **FR-004**: Only `MANAGER` may update company information; `MANAGER` and `INVENTORY_CLERK` may view it.
- **FR-005**: Supplier orders (Feature 9) and bills of lading (Feature 14) MUST read the company name and address at print time.
- **FR-006**: Every update MUST record `updatedBy` (user id) and `updatedAt`.

## Assumptions

- The business is one wholesaler ("David's Wholesale") with one or more warehouses.
- Logos and branding images are not stored in v1.

## Edge Cases

- Required field cleared → `400` with a field message; the old value stays.
- Email with an invalid format → `400` `"Enter a valid email address."`
- Two managers save at the same time → last write wins; `updatedAt` shows the latest save.
- Company row missing (bad seed) → `GET` returns `404` `"Company has not been set up."`

## Success Criteria

- **SC-001**: A manager can change company details in under 1 minute.
- **SC-002**: Non-managers get `403` on update in automated tests.
- **SC-003**: Every Gherkin scenario has at least one automated test.

---

## Key Entities

- **Company**: the wholesaler that owns the warehouses; its name and address appear on outgoing documents.

## Initial Data Model

### `companies`
| Field | Type | Rules |
|---|---|---|
| `id` | INTEGER PK | Always `1` |
| `name` | VARCHAR(100) | Required |
| `address1` / `address2` | VARCHAR(100) | `address1` required |
| `city` | VARCHAR(50) | Required |
| `state` | CHAR(2) | Required, US state code |
| `zip` | VARCHAR(10) | Required, `12345` or `12345-6789` |
| `phone` | VARCHAR(20) | Required |
| `email` | VARCHAR(100) | Optional, valid email |
| `updatedBy` | INTEGER FK | → `users.id` |
| `createdAt` / `updatedAt` | DATETIME | Timestamps |

**Associations:** `Company hasMany Warehouse`.

---

## Acceptance Criteria (Gherkin)

### US-2.1 — View company information
#### Scenario: Office user views company information
*   **Given** I am signed in as an `INVENTORY_CLERK`
*   **When** I open **Office → Company → Company Info**
*   **Then** I see the company name, address, phone, and email
*   **And** the fields are read-only and **Save** is not shown

### US-2.2 — Update company information
#### Scenario: Manager updates the phone number
*   **Given** I am signed in as a `MANAGER` on Company Info
*   **When** I change **Phone** to `405-555-0100` and click **Save**
*   **Then** the API returns `200` with the updated company
*   **And** I see **"Company information saved."**

#### Scenario: Manager clears a required field
*   **Given** I am signed in as a `MANAGER` on Company Info
*   **When** I clear **Company Name** and click **Save**
*   **Then** I see **"Company name is required."**
*   **And** the saved company name is unchanged

#### Scenario: Manager enters an invalid ZIP code
*   **Given** I am signed in as a `MANAGER`
*   **When** I send `PUT /warehouse/company` with `"zip": "7311"`
*   **Then** the API returns `400` with `{ "message": "ZIP must be 5 digits or ZIP+4." }`

#### Scenario: Clerk cannot update company information
*   **Given** I am signed in as an `INVENTORY_CLERK`
*   **When** I send `PUT /warehouse/company`
*   **Then** the API returns `403`

---

## Data Ownership & Isolation

| Rule | Requirement |
|---|---|
| **Read scope** | `MANAGER`, `INVENTORY_CLERK` (all warehouses share the one company). |
| **Write scope** | `MANAGER` only; `id` in the body is ignored (always row 1). |
| **Create / delete** | Not available through the API. |
| **UI scope** | Fields are read-only for non-managers. |

## API Requirements

| Method | Endpoint | Auth | Roles | Purpose |
|---|---|---|---|---|
| `GET` | `/warehouse/company` | Yes | MANAGER, INVENTORY_CLERK | Get company info |
| `PUT` | `/warehouse/company` | Yes | MANAGER | Update company info |

**Update request / response** (`200`):
```json
{ "name": "David's Wholesale", "address1": "123 Warehouse Road", "city": "Anytown",
  "state": "OK", "zip": "11123", "phone": "405-555-0100", "email": "office@davidswholesale.com" }
```

## Screen Requirements

### [View: Company Info] — route `company` · ![Company Info](../docs/ui/feature-2/company-info.png)
*   Path: **Office → Company → Company Info**.
*   Form fields: **Company Name**, **Address 1**, **Address 2**, **City**, **State**, **ZIP**, **Phone**, **Email**.
*   **Save** (primary) and **Cancel** for managers; read-only for clerks.
*   Success snackbar **"Company information saved."**; errors in `<v-alert type="error">`.

---

## Definition of Done

*   [ ] FR-001 – FR-006 implemented; SC-001 – SC-003 met
*   [ ] Every Gherkin scenario has an automated test; `npm test` passes
*   [ ] Seed script creates the company row
*   [ ] Reference docs (`api.md`, `data-model.md`) updated
*   [ ] Merged to `dev` through a pull request

## Out of Scope

*   Multiple companies (multi-tenant)
*   Uploading a logo
*   Company financial settings (tax IDs, bank accounts)
