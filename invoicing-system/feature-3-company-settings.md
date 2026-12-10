# Feature: Company Settings

**Feature ID:** 3
**Branch pattern:** `feature/3-company-settings`
**Status:** Draft
**Created:** 2026-12-10
**Author:** Amith Deepak
**Input:** The owner sets up the business details that print on every invoice (name, address, logo, contact info), the invoice number format, default payment terms and notes, and the time zone.
**Depends on:** [Feature 1](feature-1-user-auth-access-control.md)
**Related:** Used by [Feature 7](feature-7-draft-invoices.md), [Feature 8](feature-8-invoice-lifecycle.md), [Feature 9](feature-9-invoice-pdf-email.md), [Feature 13](feature-13-overdue-reminders-late-fees.md)

---

## User Stories

### US-3.1: Business details
**As an** admin **I want to** enter the company name, address, phone, email, and logo **so that** they appear on invoices and emails.
**Priority:** P1

### US-3.2: Invoice numbering
**As an** admin **I want to** set the invoice number prefix and next number **so that** invoice numbers continue from my old system.
**Priority:** P1

### US-3.3: Defaults
**As an** admin **I want to** set default payment terms, footer notes, and payment instructions **so that** new invoices are filled in for me.
**Priority:** P2

---

## Functional Requirements

- **FR-001**: There MUST be exactly one company settings record; it is created by the database seed.
- **FR-002**: `companyName`, `address1`, `city`, `state`, `zip`, `phone`, and `email` are required; `website` and `logo` are optional.
- **FR-003**: The logo MUST be PNG or JPG, at most 1 MB; it is resized to fit 300 × 100 px on the PDF.
- **FR-004**: `invoicePrefix` is 0–6 letters, digits, or `-`; `nextInvoiceNumber` is an integer ≥ 1 and MUST NOT be set lower than or equal to the highest number already used.
- **FR-005**: Invoice numbers are formatted `<prefix><number padded to 6 digits>`, for example `INV-001042`.
- **FR-006**: `defaultTermsDays` is 0–120 (0 means *Due on receipt*); `defaultNotes` and `paymentInstructions` are up to 1,000 characters each.
- **FR-007**: `timeZone` is an IANA name (default `America/Chicago`); it decides what "today" is for due dates and overdue checks.
- **FR-008**: Only `ADMIN` may change settings; all signed-in users may read them.
- **FR-009**: Changes apply to invoices created or finalized after the change; finalized invoices keep the details they were printed with.

## Assumptions

- One business per installation; all amounts are in US dollars.
- The logo is stored on the server's disk and referenced by path.

## Edge Cases

- Next invoice number set to `1000` when `INV-001042` exists → `409` `"Next number must be greater than 1042."`
- Logo over 1 MB or a GIF → `400` `"Logo must be a PNG or JPG under 1 MB."`
- Prefix with spaces → `400` `"Prefix may use letters, numbers, and - only."`
- Changing the prefix mid-year → new invoices use the new prefix; old numbers are unchanged.

## Success Criteria

- **SC-001**: A new installation can be set up and print a correct invoice header in under 5 minutes.
- **SC-002**: No two finalized invoices ever share a number (tested with 50 concurrent finalizations).
- **SC-003**: Every Gherkin scenario has at least one automated test.

---

## Key Entities

- **Company Settings**: the single record of business details and invoice defaults.

## Initial Data Model

### `company_settings`
| Field | Type | Rules |
|---|---|---|
| `id` | INTEGER PK | Always `1` |
| `companyName` | VARCHAR(100) | Required |
| `address1`, `address2`, `city`, `state`, `zip` | VARCHAR | `address2` optional |
| `phone`, `email`, `website` | VARCHAR(100) | `website` optional |
| `logoPath` | VARCHAR(255) | Nullable |
| `invoicePrefix` | VARCHAR(6) | Default `INV-` |
| `nextInvoiceNumber` | INTEGER | ≥ 1 |
| `defaultTermsDays` | SMALLINT | 0–120, default 30 |
| `defaultNotes` | VARCHAR(1000) | Nullable |
| `paymentInstructions` | VARCHAR(1000) | Nullable |
| `timeZone` | VARCHAR(50) | Default `America/Chicago` |
| `updatedBy` | INTEGER FK | → `users.id` |

---

## Acceptance Criteria (Gherkin)

### US-3.1 — Business details
#### Scenario: Admin saves business details
*   **Given** I am signed in as `ADMIN`
*   **When** I save company name `Acme Lawn Care`, address `100 Main St, Edmond, OK 73013`, phone `405-555-0100`, email `billing@acmelawn.test`
*   **Then** the API returns `200` and the next invoice PDF shows that header

#### Scenario: Required field missing
*   **When** I save settings with an empty company name
*   **Then** the API returns `400` with `{ "message": "Company name is required." }`

#### Scenario: Logo too large
*   **When** I upload a 3 MB PNG logo
*   **Then** the API returns `400` with `{ "message": "Logo must be a PNG or JPG under 1 MB." }`

### US-3.2 — Invoice numbering
#### Scenario: Continue numbering from the old system
*   **Given** no invoices exist yet
*   **When** I set prefix `AL-` and next number `5001`
*   **Then** the next finalized invoice is numbered `AL-005001`

#### Scenario: Next number cannot go backwards
*   **Given** invoice `INV-001042` exists
*   **When** I set next number `1000`
*   **Then** the API returns `409` with `{ "message": "Next number must be greater than 1042." }`

### US-3.3 — Defaults
#### Scenario: Default terms fill new invoices
*   **Given** default terms are `15` days
*   **When** I create an invoice dated `2026-12-10`
*   **Then** its due date is `2026-12-25`

#### Scenario: Non-admin cannot change settings
*   **Given** I am signed in as `BILLING`
*   **When** I `PUT /invoicing/settings`
*   **Then** the API returns `403`

---

## Data Ownership & Isolation

| Rule | Requirement |
|---|---|
| **Read scope** | All signed-in users. |
| **Write scope** | `ADMIN` only. |
| **Snapshot** | Finalized invoices store the company header they were issued with (Feature 8). |

## API Requirements

| Method | Endpoint | Auth | Roles | Purpose |
|---|---|---|---|---|
| `GET` | `/invoicing/settings` | Yes | All | Read settings |
| `PUT` | `/invoicing/settings` | Yes | ADMIN | Update settings |
| `POST` | `/invoicing/settings/logo` | Yes | ADMIN | Upload logo (multipart) |
| `DELETE` | `/invoicing/settings/logo` | Yes | ADMIN | Remove logo |

**Update request** (`200`):
```json
{ "companyName": "Acme Lawn Care", "invoicePrefix": "AL-", "nextInvoiceNumber": 5001, "defaultTermsDays": 15, "timeZone": "America/Chicago" }
```

## Screen Requirements

### [View: Company Settings] — route `settings` (ADMIN only)
*   Sections: **Business Details** (with logo preview and Upload/Remove), **Invoice Numbering** (prefix, next number, live example such as `AL-005001`), **Defaults** (terms days, notes, payment instructions), **Time Zone**.
*   One **Save** button; success snackbar **"Settings saved."**

---

## Definition of Done

*   [ ] FR-001 – FR-009 implemented; SC-001 – SC-003 met
*   [ ] Invoice numbers are assigned inside a database transaction with a row lock
*   [ ] Every Gherkin scenario has an automated test; `npm test` passes
*   [ ] Merged to `dev` through a pull request

## Out of Scope

*   Multiple companies or locations
*   Currencies other than US dollars
*   Custom invoice templates and colors
