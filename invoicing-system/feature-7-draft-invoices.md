# Feature: Create & Edit Draft Invoices

**Feature ID:** 7
**Branch pattern:** `feature/7-draft-invoices`
**Status:** Draft
**Created:** 2026-12-10
**Author:** Amith Deepak
**Input:** A billing clerk starts an invoice for a customer, adds lines from the catalog or as custom text, sets quantities, prices, and line discounts, and sees the subtotal, tax, and total update as they type. Drafts can be saved, changed, or deleted until they are finalized.
**Depends on:** [Feature 3](feature-3-company-settings.md), [Feature 4](feature-4-tax-rate-management.md), [Feature 5](feature-5-customer-management.md), [Feature 6](feature-6-product-service-catalog.md)
**Related:** [Feature 8 – Invoice Lifecycle](feature-8-invoice-lifecycle.md)

---

## User Stories

### US-7.1: Start an invoice
**As a** billing clerk **I want to** start an invoice for a customer with today's date and their terms filled in **so that** I only type what is different.
**Priority:** P1

### US-7.2: Add and edit lines
**As a** billing clerk **I want to** add lines by picking catalog items or typing a custom description, and change quantity, price, and discount **so that** the invoice matches the work done.
**Priority:** P1

### US-7.3: See correct totals
**As a** billing clerk **I want** subtotal, tax, and total calculated for me **so that** I never bill the wrong amount.
**Priority:** P1

### US-7.4: Save, reopen, or delete a draft
**As a** billing clerk **I want to** save an unfinished invoice and come back to it, or delete it **so that** I can finish billing later.
**Priority:** P2

### US-7.5: Find invoices
**As a** staff member **I want to** search and filter invoices by number, customer, status, and date **so that** I can find any invoice fast.
**Priority:** P1

---

## Functional Requirements

- **FR-001**: A new invoice MUST start as `DRAFT` with `issueDate` = today, `termsDays` and tax rate from the customer, `dueDate` = `issueDate` + `termsDays`, and `notes` from company defaults.
- **FR-002**: Drafts have no invoice number; they show **Draft** until finalized (Feature 8).
- **FR-003**: A line MUST have `description` (1–500 characters), `quantity` (0.01–99,999.99, 2 decimals), `unitPrice` (0–999,999.99), `discountPercent` (0–100, default 0), and `taxable`. `itemId` is optional (custom lines).
- **FR-004**: Picking a catalog item MUST copy its name/description, `unitPrice`, `unit`, and `taxable` onto the line; the clerk may change them on this line.
- **FR-005**: Calculations MUST be done on the server and shown live in the UI with the same rules:
  - `lineTotal = round(quantity × unitPrice × (1 − discountPercent / 100), 2)`
  - `subtotal = Σ lineTotal`
  - `taxableSubtotal = Σ lineTotal where taxable`
  - `taxTotal = round(taxableSubtotal × ratePercent / 100, 2)` (0 when the customer is tax-exempt)
  - `total = subtotal + taxTotal`; `balanceDue = total − amountPaid − creditsApplied`
- **FR-006**: A draft MAY have 1–100 lines; lines keep the order the clerk sets (drag to reorder).
- **FR-007**: `dueDate` MUST be on or after `issueDate`; editing `termsDays` recalculates `dueDate`, and editing `dueDate` directly sets `termsDays` to the difference.
- **FR-008**: `poNumber` (up to 30 characters), customer-facing `notes`, and an internal `memo` are optional.
- **FR-009**: Only `DRAFT` invoices can be edited or deleted; any change to a finalized invoice returns `409` (Feature 8 covers voids and credits).
- **FR-010**: The invoice list MUST filter by status (including calculated *Overdue*), customer, date range, and search by number or PO; sort by date, number, due date, or balance; page 25 per page.
- **FR-011**: `ADMIN` and `BILLING` create, edit, and delete drafts; `VIEWER` reads.

## Assumptions

- Tax is one rate per invoice, from the customer (Feature 4).
- A draft can be saved with no lines, but cannot be finalized without at least one line with a total above `$0.00`.

## Edge Cases

- Inactive customer selected through the API → `400` `"Customer is inactive."`
- Quantity `0` or blank → `400` `"Quantity must be greater than 0."`
- Discount `120%` → `400` `"Discount must be between 0 and 100."`
- Two clerks edit the same draft → the second save with an old `updatedAt` gets `409` `"This invoice was changed by someone else. Reload to see the latest."`
- Customer's tax rate changes while the draft is open → the draft keeps its rate until the clerk picks **Refresh tax rate**.

## Success Criteria

- **SC-001**: UI totals and server totals match to the cent for 500 randomly generated invoices.
- **SC-002**: A clerk can create a 5-line invoice in under 2 minutes.
- **SC-003**: Every Gherkin scenario has at least one automated test.

---

## Key Entities

- **Invoice**: a bill to one customer, with dates, terms, tax, totals, and status.
- **Invoice Line**: one product or service charge on an invoice.

## Initial Data Model

### `invoices`
| Field | Type | Rules |
|---|---|---|
| `id` | INTEGER PK | |
| `invoiceNumber` | VARCHAR(12) | Null while `DRAFT`; unique once set |
| `customerId` | INTEGER FK | → `customers.id` |
| `status` | ENUM(`DRAFT`,`SENT`,`PARTIAL`,`PAID`,`VOID`) | Default `DRAFT` |
| `issueDate`, `dueDate` | DATE | `dueDate` ≥ `issueDate` |
| `termsDays` | SMALLINT | 0–120 |
| `poNumber` | VARCHAR(30) | Optional |
| `taxRateId` | INTEGER FK | → `tax_rates.id`, nullable if exempt |
| `taxRatePercent` | DECIMAL(6,3) | Copied from the rate |
| `subtotal`, `taxTotal`, `total` | DECIMAL(12,2) | Calculated |
| `amountPaid`, `creditsApplied`, `balanceDue` | DECIMAL(12,2) | Default 0 / `total` |
| `notes` | VARCHAR(1000) | Prints on invoice |
| `memo` | VARCHAR(1000) | Internal only |
| `createdBy`, `updatedBy` | INTEGER FK | → `users.id` |
| `createdAt`, `updatedAt` | DATETIME | |

### `invoice_lines`
| Field | Type | Rules |
|---|---|---|
| `id` | INTEGER PK | |
| `invoiceId` | INTEGER FK | → `invoices.id`, cascade delete for drafts |
| `itemId` | INTEGER FK | → `items.id`, nullable |
| `sortOrder` | SMALLINT | |
| `description` | VARCHAR(500) | Required |
| `unit` | VARCHAR(10) | Optional |
| `quantity` | DECIMAL(9,2) | > 0 |
| `unitPrice` | DECIMAL(12,2) | ≥ 0 |
| `discountPercent` | DECIMAL(5,2) | 0–100 |
| `taxable` | BOOLEAN | |
| `lineTotal` | DECIMAL(12,2) | Calculated |
| `isLateFee` | BOOLEAN | Default `false` (Feature 13) |

**Associations:** `Customer hasMany Invoice`, `Invoice hasMany InvoiceLine`, `Item hasMany InvoiceLine`.

---

## Acceptance Criteria (Gherkin)

### US-7.1 — Start an invoice
#### Scenario: New draft uses customer terms
*   **Given** customer `Oak Ridge HOA` has terms `30` days and tax rate `Edmond OK 8.250%`
*   **When** I start an invoice for Oak Ridge on `2026-12-10`
*   **Then** a `DRAFT` is created with due date `2027-01-09` and tax rate `8.250%`

#### Scenario: Inactive customer
*   **Given** customer `Old Farm` is inactive
*   **When** I `POST /invoicing/invoices` for `Old Farm`
*   **Then** the API returns `400` with `{ "message": "Customer is inactive." }`

### US-7.2 — Add and edit lines
#### Scenario: Add a catalog item
*   **Given** item `MOW-S` is `$45.00` per `VISIT`, non-taxable
*   **When** I add `MOW-S` with quantity `4`
*   **Then** the line shows `4 VISIT × $45.00 = $180.00`, not taxable

#### Scenario: Add a custom line
*   **When** I add the line `Storm cleanup – fallen limbs`, quantity `3`, price `65.00`, taxable off
*   **Then** the line total is `$195.00`

#### Scenario: Invalid quantity
*   **When** I save a line with quantity `0`
*   **Then** the API returns `400` with `{ "message": "Quantity must be greater than 0." }`

#### Scenario: Invalid discount
*   **When** I save a line with discount `120`
*   **Then** the API returns `400` with `{ "message": "Discount must be between 0 and 100." }`

### US-7.3 — See correct totals
#### Scenario: Mixed taxable lines with a discount
*   **Given** a draft with tax rate `8.250%`
*   **And** line `MOW-S` quantity `4` × `$45.00`, non-taxable
*   **And** line `MULCH` quantity `10` × `$4.50`, taxable, discount `10%`
*   **When** the totals are calculated
*   **Then** subtotal is `$220.50`, tax is `$3.34`, and total is `$223.84`

#### Scenario: Tax-exempt customer
*   **Given** customer `First Church` is tax-exempt
*   **When** I add a taxable `MULCH` line for `$45.00`
*   **Then** tax is `$0.00` and total is `$45.00`

### US-7.4 — Save, reopen, or delete a draft
#### Scenario: Delete a draft
*   **Given** I have a `DRAFT` invoice for Oak Ridge
*   **When** I click **Delete Draft** and confirm
*   **Then** the API returns `204` and the draft is gone from the list

#### Scenario: Finalized invoice cannot be edited
*   **Given** invoice `INV-001042` is `SENT`
*   **When** I `PUT /invoicing/invoices/42` to change a quantity
*   **Then** the API returns `409` with `{ "message": "Only draft invoices can be edited." }`

#### Scenario: Someone else changed the draft
*   **Given** Pat and Sam both opened the same draft
*   **And** Pat saved a change
*   **When** Sam saves with the old version
*   **Then** the API returns `409` with `{ "message": "This invoice was changed by someone else. Reload to see the latest." }`

### US-7.5 — Find invoices
#### Scenario: Filter overdue invoices
*   **Given** today is `2027-01-15` and `INV-001042` was due `2027-01-09` with balance `$223.84`
*   **When** I filter the list by **Overdue**
*   **Then** `INV-001042` is listed with **6 days overdue**

---

## Data Ownership & Isolation

| Rule | Requirement |
|---|---|
| **Read scope** | All roles see all invoices. |
| **Write scope** | `ADMIN`, `BILLING` write drafts only. |
| **Calculation** | Totals are always recalculated on the server; client-sent totals are ignored. |
| **Concurrency** | Saves send `updatedAt`; a stale value returns `409`. |

## API Requirements

| Method | Endpoint | Auth | Roles | Purpose |
|---|---|---|---|---|
| `GET` | `/invoicing/invoices?status=&customerId=&from=&to=&search=&sort=&page=` | Yes | All | List |
| `GET` | `/invoicing/invoices/:id` | Yes | All | Invoice with lines |
| `POST` | `/invoicing/invoices` | Yes | ADMIN, BILLING | Create draft |
| `PUT` | `/invoicing/invoices/:id` | Yes | ADMIN, BILLING | Update draft header and lines |
| `DELETE` | `/invoicing/invoices/:id` | Yes | ADMIN, BILLING | Delete draft |
| `POST` | `/invoicing/invoices/preview-totals` | Yes | ADMIN, BILLING | Calculate totals without saving |

**Update draft request** (`200`):
```json
{ "issueDate": "2026-12-10", "termsDays": 30, "poNumber": "HOA-77", "updatedAt": "2026-12-10T15:02:11Z",
  "lines": [ { "itemId": 3, "description": "Lawn mowing – small yard", "quantity": 4, "unitPrice": 45.00, "discountPercent": 0, "taxable": false },
             { "itemId": 7, "description": "Mulch bag", "quantity": 10, "unitPrice": 4.50, "discountPercent": 10, "taxable": true } ] }
```
```json
{ "id": 42, "status": "DRAFT", "invoiceNumber": null, "subtotal": "220.50", "taxTotal": "3.34", "total": "223.84", "balanceDue": "223.84", "dueDate": "2027-01-09" }
```

## Screen Requirements

### [View: Invoices] — route `invoices`
*   Status chips (All, Draft, Sent, Partial, Paid, Overdue, Void), customer filter, date range, search. **+ New Invoice**.
*   Table: Number (or **Draft**), Customer, Issue Date, Due Date, Total, Balance, Status chip (red **Overdue** when late).

### [View: Invoice Editor] — route `invoice-edit/:id`
*   Header: customer picker, issue date, terms, due date, PO number.
*   Lines table: item picker or free text, description, quantity, unit, price, discount %, taxable checkbox, line total, delete icon; drag handle to reorder; **+ Add Line**.
*   Totals panel: Subtotal, Tax (rate shown), Total.
*   Notes and internal memo fields. Buttons: **Save Draft**, **Delete Draft**, **Preview**, **Finalize & Send** (Feature 8/9).

---

## Definition of Done

*   [ ] FR-001 – FR-011 implemented; SC-001 – SC-003 met
*   [ ] One shared `calculateTotals` module used by the API and mirrored by a UI helper with the same tests
*   [ ] Every Gherkin scenario has an automated test; `npm test` passes
*   [ ] Merged to `dev` through a pull request

## Out of Scope

*   Invoice-level discounts or coupons
*   Multiple currencies and exchange rates
*   Time tracking that creates lines automatically
