# Feature: Payment Recording

**Feature ID:** 10
**Branch pattern:** `feature/10-payment-recording`
**Status:** Draft
**Created:** 2026-12-10
**Author:** Amith Deepak
**Input:** When a customer pays (check, cash, card, bank transfer), the clerk records the payment once and applies it to one or more open invoices. Partial payments leave a balance; overpayments become credit for future invoices. A payment entered by mistake can be deleted, and a receipt can be emailed.
**Depends on:** [Feature 5](feature-5-customer-management.md), [Feature 8](feature-8-invoice-lifecycle.md)
**Related:** [Feature 9](feature-9-invoice-pdf-email.md) (email), [Feature 14](feature-14-customer-statements.md), [Feature 15](feature-15-reports-dashboard.md)

---

## User Stories

### US-10.1: Record a payment
**As a** billing clerk **I want to** record a customer's payment with date, amount, method, and reference **so that** their balance is correct.
**Priority:** P1

### US-10.2: Apply to several invoices
**As a** billing clerk **I want** one payment to be split across several invoices, oldest first unless I change it **so that** one check can pay many invoices.
**Priority:** P1

### US-10.3: Overpayments become credit
**As a** billing clerk **I want** any amount not applied to stay as customer credit and be applied to a later invoice **so that** money is never lost.
**Priority:** P2

### US-10.4: Fix a mistake
**As a** billing clerk **I want to** delete a payment recorded in error **so that** the invoices go back to their correct balances.
**Priority:** P2

### US-10.5: Send a receipt
**As a** billing clerk **I want to** email a payment receipt **so that** the customer has proof of payment.
**Priority:** P3

---

## Functional Requirements

- **FR-001**: A payment MUST have `customerId`, `paymentDate` (not in the future), `amount` (0.01–999,999.99), and `method` (`CHECK`, `CASH`, `CARD`, `ACH`, `OTHER`); `reference` (check number, last 4 of card, transfer id) is required for `CHECK` and optional otherwise.
- **FR-002**: The form MUST list the customer's open invoices (`SENT`, `PARTIAL`) oldest due date first and suggest applying the amount oldest first; the clerk may change each applied amount.
- **FR-003**: An applied amount MUST be > 0 and ≤ that invoice's `balanceDue`; the total applied MUST be ≤ the payment amount.
- **FR-004**: `unappliedAmount = amount − Σ applied`; it is shown as the customer's available credit.
- **FR-005**: Applying money MUST update each invoice's `amountPaid`, `balanceDue`, and status (Feature 8, FR-005) in the same transaction, and add a history entry.
- **FR-006**: Unapplied payment money MAY later be applied to any open invoice of the same customer.
- **FR-007**: Deleting a payment MUST remove all its applications and restore invoice balances and statuses; it requires a reason and is logged.
- **FR-008**: Payments MUST be numbered `PMT-000001` in order.
- **FR-009**: A receipt email (Feature 9 log type `RECEIPT`) lists the payment and each invoice it paid with the remaining balance.
- **FR-010**: `ADMIN` and `BILLING` record, apply, and delete; `VIEWER` reads.

## Assumptions

- Card and bank payments are processed outside the system; this records that they happened.
- Refunds of cash to a customer are out of scope (credit stays on account).

## Edge Cases

- Payment for a customer with no open invoices → saved entirely as unapplied credit with the message **"No open invoices. $X saved as credit."**
- Apply `$300.00` to an invoice with balance `$223.84` → `400` `"Amount applied to INV-001042 is more than its balance ($223.84)."`
- Payment date tomorrow → `400` `"Payment date cannot be in the future."`
- Check payment without a check number → `400` `"Check number is required."`
- Deleting a payment whose credit was already applied elsewhere → that application is removed too and both invoices are listed in the confirmation.
- Payment on a `VOID` invoice → not listed and rejected by the API.

## Success Criteria

- **SC-001**: For every customer, Σ invoice totals − Σ applied payments − Σ applied credits = Σ balances due, in 100% of tests.
- **SC-002**: A clerk can record a check that pays 3 invoices in under 1 minute.
- **SC-003**: Every Gherkin scenario has at least one automated test.

---

## Key Entities

- **Payment**: money received from a customer on a date by a method.
- **Payment Application**: the part of a payment applied to one invoice.

## Initial Data Model

### `payments`
| Field | Type | Rules |
|---|---|---|
| `id` | INTEGER PK | |
| `paymentNumber` | VARCHAR(10) | Unique, `PMT-000001` |
| `customerId` | INTEGER FK | → `customers.id` |
| `paymentDate` | DATE | ≤ today |
| `amount` | DECIMAL(12,2) | > 0 |
| `method` | ENUM(`CHECK`,`CASH`,`CARD`,`ACH`,`OTHER`) | |
| `reference` | VARCHAR(50) | Required for `CHECK` |
| `unappliedAmount` | DECIMAL(12,2) | ≥ 0 |
| `notes` | VARCHAR(500) | Optional |
| `createdBy` | INTEGER FK | → `users.id` |
| `deletedAt`, `deletedBy`, `deleteReason` | | Soft delete for the audit trail |

### `payment_applications`
| Field | Type | Rules |
|---|---|---|
| `id` | INTEGER PK | |
| `paymentId` | INTEGER FK | → `payments.id` |
| `invoiceId` | INTEGER FK | → `invoices.id` |
| `amountApplied` | DECIMAL(12,2) | > 0 |
| `appliedAt` | DATETIME | |

**Associations:** `Customer hasMany Payment`, `Payment hasMany PaymentApplication`, `Invoice hasMany PaymentApplication`.

---

## Acceptance Criteria (Gherkin)

### US-10.1 — Record a payment
#### Scenario: Full payment of one invoice
*   **Given** `INV-001042` for Oak Ridge has balance `$223.84`
*   **When** I record a `CHECK` #`1204` for `$223.84` on `2026-12-20` applied to `INV-001042`
*   **Then** payment `PMT-000001` is saved and `INV-001042` is `PAID` with balance `$0.00`

#### Scenario: Check without a number
*   **When** I record a `CHECK` payment with no reference
*   **Then** the API returns `400` with `{ "message": "Check number is required." }`

#### Scenario: Future date
*   **Given** today is `2026-12-20`
*   **When** I record a payment dated `2026-12-21`
*   **Then** the API returns `400` with `{ "message": "Payment date cannot be in the future." }`

### US-10.2 — Apply to several invoices
#### Scenario: One check pays two invoices oldest first
*   **Given** Oak Ridge owes `INV-001042` `$223.84` (due Jan 9) and `INV-001044` `$500.00` (due Jan 20)
*   **When** I record a `$600.00` check and accept the suggested split
*   **Then** `INV-001042` is `PAID`
*   **And** `INV-001044` is `PARTIAL` with balance `$123.84`

#### Scenario: Applied more than the balance
*   **When** I apply `$300.00` to `INV-001042` with balance `$223.84`
*   **Then** the API returns `400` with `{ "message": "Amount applied to INV-001042 is more than its balance ($223.84)." }`

### US-10.3 — Overpayments become credit
#### Scenario: Overpayment saved as credit
*   **Given** Oak Ridge owes `$723.84` in total
*   **When** I record an `$800.00` payment applied to both invoices
*   **Then** both invoices are `PAID` and Oak Ridge shows **Available credit $76.16**

#### Scenario: Apply credit to a new invoice
*   **Given** Oak Ridge has `$76.16` unapplied from `PMT-000002`
*   **And** new invoice `INV-001050` for `$90.00`
*   **When** I click **Apply Credit** on `INV-001050`
*   **Then** `INV-001050` is `PARTIAL` with balance `$13.84` and available credit is `$0.00`

### US-10.4 — Fix a mistake
#### Scenario: Delete a payment
*   **Given** `PMT-000001` paid `INV-001042` in full
*   **When** I delete `PMT-000001` with reason `Check bounced`
*   **Then** `INV-001042` is `SENT` again with balance `$223.84`
*   **And** the history shows `Payment PMT-000001 deleted: Check bounced`

### US-10.5 — Send a receipt
#### Scenario: Email a receipt
*   **When** I click **Email Receipt** on `PMT-000001`
*   **Then** Oak Ridge receives a receipt listing `INV-001042 – $223.84 – balance $0.00`

#### Scenario: Viewer cannot record payments
*   **Given** I am signed in as `VIEWER`
*   **When** I `POST /invoicing/payments`
*   **Then** the API returns `403`

---

## Data Ownership & Isolation

| Rule | Requirement |
|---|---|
| **Same customer** | A payment can only be applied to invoices of the customer who paid; otherwise `400`. |
| **Write scope** | `ADMIN`, `BILLING`. |
| **Audit** | Deleted payments are soft-deleted and stay visible in history and reports as deleted. |
| **Transactions** | Payment, applications, and invoice balances are saved in one database transaction. |

## API Requirements

| Method | Endpoint | Auth | Roles | Purpose |
|---|---|---|---|---|
| `GET` | `/invoicing/payments?customerId=&from=&to=&method=` | Yes | All | List |
| `GET` | `/invoicing/customers/:id/open-invoices` | Yes | All | Invoices with balance, oldest first |
| `POST` | `/invoicing/payments` | Yes | ADMIN, BILLING | Record and apply |
| `POST` | `/invoicing/payments/:id/apply` | Yes | ADMIN, BILLING | Apply unapplied amount |
| `DELETE` | `/invoicing/payments/:id` | Yes | ADMIN, BILLING | Delete with `{ "reason": "..." }` |
| `POST` | `/invoicing/payments/:id/receipt` | Yes | ADMIN, BILLING | Email receipt |

**Record payment request** (`201`):
```json
{ "customerId": 1, "paymentDate": "2026-12-20", "amount": 600.00, "method": "CHECK", "reference": "1204",
  "applications": [ { "invoiceId": 42, "amount": 223.84 }, { "invoiceId": 44, "amount": 376.16 } ] }
```
```json
{ "id": 2, "paymentNumber": "PMT-000002", "amount": "600.00", "unappliedAmount": "0.00",
  "invoices": [ { "invoiceNumber": "INV-001042", "status": "PAID", "balanceDue": "0.00" }, { "invoiceNumber": "INV-001044", "status": "PARTIAL", "balanceDue": "123.84" } ] }
```

## Screen Requirements

### [View: Payments] — route `payments`
*   Filters: customer, date range, method. Table: Number, Date, Customer, Method, Reference, Amount, Unapplied. **+ Record Payment**.

### [Dialog: Record Payment]
*   Customer picker (pre-filled from an invoice or customer page), date, amount, method, reference, notes.
*   Open invoices table with checkboxes and an editable **Apply** amount per row; running **Applied** and **Unapplied** totals. **Save**, **Save & Email Receipt**, **Cancel**.

---

## Definition of Done

*   [ ] FR-001 – FR-010 implemented; SC-001 – SC-003 met
*   [ ] Balance rule (SC-001) checked by a test that runs after every payment test
*   [ ] Every Gherkin scenario has an automated test; `npm test` passes
*   [ ] Merged to `dev` through a pull request

## Out of Scope

*   Taking card or bank payments online
*   Bank reconciliation and deposit batches
*   Cash refunds to customers
