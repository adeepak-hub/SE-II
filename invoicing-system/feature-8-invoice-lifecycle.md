# Feature: Invoice Lifecycle (Finalize, Void, Duplicate)

**Feature ID:** 8
**Branch pattern:** `feature/8-invoice-lifecycle`
**Status:** Draft
**Created:** 2026-12-10
**Author:** Amith Deepak
**Input:** When a draft is ready, the clerk finalizes it: it gets the next invoice number and is locked so the amount the customer sees can't change. A mistaken invoice with no money applied can be voided with a reason. Any invoice can be copied into a new draft. Every invoice keeps a history of who did what.
**Depends on:** [Feature 3](feature-3-company-settings.md), [Feature 7](feature-7-draft-invoices.md)
**Related:** [Feature 9](feature-9-invoice-pdf-email.md), [Feature 10](feature-10-payment-recording.md), [Feature 11](feature-11-credit-memos.md)

---

## User Stories

### US-8.1: Finalize an invoice
**As a** billing clerk **I want to** finalize a draft **so that** it gets an invoice number and can be sent and paid.
**Priority:** P1

### US-8.2: Void an invoice
**As a** billing clerk **I want to** void an invoice that was made by mistake, with a reason **so that** the customer no longer owes it and the number is not reused.
**Priority:** P1

### US-8.3: Duplicate an invoice
**As a** billing clerk **I want to** copy an existing invoice into a new draft **so that** I can bill similar work quickly.
**Priority:** P2

### US-8.4: Invoice history
**As the** owner **I want to** see who created, changed, finalized, sent, paid, or voided an invoice and when **so that** I can answer questions and catch mistakes.
**Priority:** P2

---

## Functional Requirements

- **FR-001**: Finalizing MUST require at least one line and a `total` greater than `$0.00`; otherwise `400` `"Add at least one line with an amount before finalizing."`
- **FR-002**: Finalizing MUST, in one transaction: lock the settings row, assign `invoiceNumber` from `nextInvoiceNumber` (Feature 3), add 1 to `nextInvoiceNumber`, set `status = SENT`, set `finalizedAt`, recalculate totals, and save a snapshot of the company header and customer bill-to address.
- **FR-003**: Invoice numbers MUST be unique and never reused, including for voided invoices.
- **FR-004**: After finalizing, lines, customer, dates, tax, and totals MUST NOT change (`409` `"Finalized invoices cannot be edited. Void it or issue a credit memo."`). Only `notes`, `memo`, and `poNumber` may still be edited.
- **FR-005**: Status changes automatically with money applied (Features 10, 11): `SENT` → `PARTIAL` when `0 < balanceDue < total`; → `PAID` when `balanceDue = 0`; back to `SENT` or `PARTIAL` if a payment is deleted.
- **FR-006**: Void MUST require a reason (5–200 characters) and is allowed only when `amountPaid = 0` and `creditsApplied = 0`; otherwise `409` `"Remove payments and credits before voiding."`
- **FR-007**: A voided invoice keeps its number, lines, and totals for the record, shows a **VOID** watermark, and has `balanceDue = 0`. Voids cannot be undone.
- **FR-008**: Duplicate MUST create a new `DRAFT` for the same customer (if active) with the same lines at **current** catalog prices for catalog lines, today's issue date, and the customer's current terms and tax rate.
- **FR-009**: Every create, draft save, finalize, email, payment, credit, late fee, and void MUST add an entry to the invoice's activity history with user, time, and a short description.
- **FR-010**: `ADMIN` and `BILLING` finalize, void, and duplicate; `VIEWER` reads history.

## Assumptions

- Finalizing is usually followed right away by emailing (Feature 9), but it can also be marked sent without email (for printed invoices).
- Changing a finalized invoice is done with a credit memo (Feature 11) or a void and a new invoice.

## Edge Cases

- Two clerks finalize drafts at the same moment → each gets a different, sequential number (row lock).
- Finalize a draft whose customer was deactivated → `409` `"Customer is inactive."`
- Duplicate an invoice that has a custom (non-catalog) line → the line is copied as typed.
- Duplicate an invoice whose catalog item is now inactive → the line is copied with its old price and a warning **"1 item is no longer active."**
- Void an invoice that is already `VOID` → `409` `"Invoice is already void."`

## Success Criteria

- **SC-001**: 0 duplicate or skipped numbers across 1,000 finalizations in a load test (deleted drafts never consume a number).
- **SC-002**: 100% of state changes appear in the activity history.
- **SC-003**: Every Gherkin scenario has at least one automated test.

---

## Key Entities

- **Invoice** (from Feature 7), plus finalize/void fields and a snapshot of header data.
- **Invoice Activity**: one entry in an invoice's history.

## Initial Data Model

### `invoices` (added fields)
| Field | Type | Rules |
|---|---|---|
| `finalizedAt` | DATETIME | Set on finalize |
| `finalizedBy` | INTEGER FK | → `users.id` |
| `billToSnapshot` | JSON | Customer name and address at finalize |
| `companySnapshot` | JSON | Company header at finalize |
| `voidedAt` | DATETIME | Nullable |
| `voidedBy` | INTEGER FK | Nullable |
| `voidReason` | VARCHAR(200) | Required when void |
| `duplicatedFromId` | INTEGER FK | → `invoices.id`, nullable |

### `invoice_activity`
| Field | Type | Rules |
|---|---|---|
| `id` | INTEGER PK | |
| `invoiceId` | INTEGER FK | → `invoices.id` |
| `userId` | INTEGER FK | → `users.id`, null for scheduled jobs |
| `action` | ENUM(`CREATED`,`UPDATED`,`FINALIZED`,`EMAILED`,`PAYMENT`,`CREDIT`,`LATE_FEE`,`REMINDER`,`VOIDED`) | |
| `detail` | VARCHAR(500) | e.g. `Payment $100.00 (CHECK 1204)` |
| `createdAt` | DATETIME | |

---

## Acceptance Criteria (Gherkin)

### US-8.1 — Finalize an invoice
#### Scenario: Finalize assigns the next number
*   **Given** settings prefix `INV-` and next number `1042`
*   **And** a `DRAFT` for Oak Ridge with total `$223.84`
*   **When** I click **Finalize**
*   **Then** the invoice becomes `INV-001042` with status `SENT`
*   **And** the next number is `1043`

#### Scenario: Empty draft cannot be finalized
*   **Given** a `DRAFT` with no lines
*   **When** I finalize it
*   **Then** the API returns `400` with `{ "message": "Add at least one line with an amount before finalizing." }`

#### Scenario: Finalized invoice is locked
*   **Given** `INV-001042` is `SENT`
*   **When** I change a line quantity
*   **Then** the API returns `409` with `{ "message": "Finalized invoices cannot be edited. Void it or issue a credit memo." }`

#### Scenario: Deleted drafts do not use numbers
*   **Given** next number is `1043`
*   **When** I create and delete three drafts, then finalize a fourth
*   **Then** the fourth is `INV-001043`

### US-8.2 — Void an invoice
#### Scenario: Void an unpaid invoice
*   **Given** `INV-001043` is `SENT` with no payments or credits
*   **When** I void it with reason `Billed wrong customer`
*   **Then** its status is `VOID`, balance is `$0.00`, and it still shows number `INV-001043`

#### Scenario: Paid invoice cannot be voided
*   **Given** `INV-001042` has a `$100.00` payment applied
*   **When** I void it
*   **Then** the API returns `409` with `{ "message": "Remove payments and credits before voiding." }`

#### Scenario: Reason required
*   **When** I void an invoice with reason `x`
*   **Then** the API returns `400` with `{ "message": "Void reason must be 5 to 200 characters." }`

### US-8.3 — Duplicate an invoice
#### Scenario: Duplicate uses current prices
*   **Given** `INV-001042` has `MOW-S` at `$45.00` and `MOW-S` now costs `$50.00`
*   **When** I click **Duplicate** on `2027-02-01`
*   **Then** a new `DRAFT` is created dated `2027-02-01` with `MOW-S` at `$50.00`

### US-8.4 — Invoice history
#### Scenario: History shows each step
*   **Given** Pat created and finalized `INV-001042` and Sam recorded a `$100.00` check
*   **When** I open the **History** tab
*   **Then** I see `Created by Pat Lee`, `Finalized as INV-001042 by Pat Lee`, and `Payment $100.00 (CHECK 1204) by Sam Diaz` with times

#### Scenario: Viewer cannot void
*   **Given** I am signed in as `VIEWER`
*   **When** I `POST /invoicing/invoices/42/void`
*   **Then** the API returns `403`

---

## Data Ownership & Isolation

| Rule | Requirement |
|---|---|
| **Read scope** | All roles, including history. |
| **Write scope** | `ADMIN`, `BILLING`. |
| **Immutability** | Finalized money fields change only through payments, credits, late fees, or void. |
| **History** | `invoice_activity` rows are insert-only; no update or delete endpoint exists. |

## API Requirements

| Method | Endpoint | Auth | Roles | Purpose |
|---|---|---|---|---|
| `POST` | `/invoicing/invoices/:id/finalize` | Yes | ADMIN, BILLING | Assign number, lock (body `{ "send": true }` also emails – Feature 9) |
| `POST` | `/invoicing/invoices/:id/void` | Yes | ADMIN, BILLING | Void with reason |
| `POST` | `/invoicing/invoices/:id/duplicate` | Yes | ADMIN, BILLING | Copy to new draft |
| `PATCH` | `/invoicing/invoices/:id/notes` | Yes | ADMIN, BILLING | Edit notes, memo, PO on a finalized invoice |
| `GET` | `/invoicing/invoices/:id/activity` | Yes | All | History |

**Finalize response** (`200`):
```json
{ "id": 42, "invoiceNumber": "INV-001042", "status": "SENT", "finalizedAt": "2026-12-10T15:10:00Z", "total": "223.84", "balanceDue": "223.84" }
```

## Screen Requirements

### [View: Invoice Detail] — route `invoice/:id`
*   Read-only invoice layout like the PDF, status chip, and balance due.
*   Buttons by status — Draft: **Edit**, **Finalize**, **Delete**; Sent/Partial: **Send Email**, **Record Payment**, **Credit Memo**, **Void**, **Duplicate**; Paid: **Duplicate**, **Download PDF**; Void: **Duplicate**.
*   **History** tab listing activity newest first.

### [Dialog: Void Invoice]
*   Warning **"Voiding cannot be undone."**, reason field, **Void Invoice** (red), **Cancel**.

---

## Definition of Done

*   [ ] FR-001 – FR-010 implemented; SC-001 – SC-003 met
*   [ ] Number assignment tested under concurrency
*   [ ] Every Gherkin scenario has an automated test; `npm test` passes
*   [ ] Merged to `dev` through a pull request

## Out of Scope

*   Approval workflow before finalizing
*   Undo of a void
*   Editing finalized lines (use credit memos)
