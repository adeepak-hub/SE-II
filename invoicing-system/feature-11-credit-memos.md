# Feature: Credit Memos

**Feature ID:** 11
**Branch pattern:** `feature/11-credit-memos`
**Status:** Draft
**Created:** 2026-12-10
**Author:** Amith Deepak
**Input:** When a finalized invoice was too high (returned goods, a missed visit, a billing mistake, a goodwill discount), the clerk issues a credit memo instead of editing the invoice. The credit lowers what the customer owes on that invoice or stays on account for later.
**Depends on:** [Feature 7](feature-7-draft-invoices.md), [Feature 8](feature-8-invoice-lifecycle.md)
**Related:** [Feature 9](feature-9-invoice-pdf-email.md), [Feature 10](feature-10-payment-recording.md), [Feature 14](feature-14-customer-statements.md)

---

## User Stories

### US-11.1: Issue a credit memo
**As a** billing clerk **I want to** create a credit memo with lines, amounts, and a reason **so that** I can correct an invoice without changing it.
**Priority:** P1

### US-11.2: Apply a credit
**As a** billing clerk **I want to** apply a credit memo to one or more open invoices **so that** their balances go down.
**Priority:** P1

### US-11.3: Keep credit on account
**As a** billing clerk **I want** an unapplied credit to stay available on the customer's account **so that** it can be used on a future invoice.
**Priority:** P2

### US-11.4: Send and void credit memos
**As a** billing clerk **I want to** email the credit memo PDF and void one made in error **so that** the customer and our records agree.
**Priority:** P2

---

## Functional Requirements

- **FR-001**: A credit memo MUST have `customerId`, `issueDate`, `reason` (`RETURN`, `SERVICE_ISSUE`, `BILLING_ERROR`, `GOODWILL`, `OTHER`), a note (up to 500 characters), and 1–50 lines; `originalInvoiceId` is optional.
- **FR-002**: Lines use the same fields and math as invoice lines (Feature 7 FR-005). Tax uses the original invoice's `taxRatePercent` if linked, otherwise the customer's current rate; tax-exempt customers get no tax.
- **FR-003**: When linked to an invoice, the credit memo total MUST NOT exceed that invoice's `total` minus earlier credit memos against it (`400` `"Credit is more than the invoice total still creditable ($X)."`).
- **FR-004**: Credit memos are numbered `CM-000001` in order when saved; they cannot be edited after saving (void and reissue instead).
- **FR-005**: Applying a credit works like a payment application (Feature 10 FR-003, FR-005): applied amount ≤ invoice `balanceDue`, ≤ credit remaining; updates `creditsApplied`, `balanceDue`, status, and history in one transaction.
- **FR-006**: If linked to an invoice, the credit is offered for that invoice first; the clerk can choose **Apply now**.
- **FR-007**: Credit memo status is `OPEN` while it has a remaining amount, `APPLIED` when fully used, or `VOID`.
- **FR-008**: A credit memo can be voided only when nothing has been applied (`409` `"Unapply this credit before voiding."`); unapplying removes the applications and restores invoice balances.
- **FR-009**: The PDF says **CREDIT MEMO**, shows the original invoice number if linked, lines, tax, total, and amount applied; it can be emailed (log type `INVOICE` with credit memo id).
- **FR-010**: `ADMIN` and `BILLING` create, apply, and void; `VIEWER` reads.

## Assumptions

- Refunds of money are out of scope; credit stays on the customer's account.
- A credit memo can be issued for a `PAID` invoice; the credit then stays on account.

## Edge Cases

- Credit memo for a `VOID` invoice → `400` `"Cannot credit a void invoice."`
- Applying a credit to another customer's invoice → `400` `"Credit and invoice must belong to the same customer."`
- Credit total `$0.00` → `400` `"Credit memo total must be greater than $0.00."`
- Two credits against the same invoice that together exceed its total → the second is rejected by FR-003.

## Success Criteria

- **SC-001**: The customer balance rule in Feature 10 (SC-001) still holds after every credit test.
- **SC-002**: A clerk can issue and apply a one-line credit in under 1 minute.
- **SC-003**: Every Gherkin scenario has at least one automated test.

---

## Key Entities

- **Credit Memo**: a document that reduces what a customer owes.
- **Credit Memo Line**: one item or amount being credited.
- **Credit Application**: the part of a credit memo applied to one invoice.

## Initial Data Model

### `credit_memos`
| Field | Type | Rules |
|---|---|---|
| `id` | INTEGER PK | |
| `memoNumber` | VARCHAR(10) | Unique, `CM-000001` |
| `customerId` | INTEGER FK | → `customers.id` |
| `originalInvoiceId` | INTEGER FK | → `invoices.id`, nullable |
| `issueDate` | DATE | |
| `reason` | ENUM(`RETURN`,`SERVICE_ISSUE`,`BILLING_ERROR`,`GOODWILL`,`OTHER`) | |
| `note` | VARCHAR(500) | |
| `taxRatePercent` | DECIMAL(6,3) | |
| `subtotal`, `taxTotal`, `total` | DECIMAL(12,2) | Calculated |
| `amountApplied` | DECIMAL(12,2) | Default 0 |
| `status` | ENUM(`OPEN`,`APPLIED`,`VOID`) | |
| `createdBy` | INTEGER FK | → `users.id` |

### `credit_memo_lines`
Same columns as `invoice_lines` with `creditMemoId` instead of `invoiceId`.

### `credit_applications`
| Field | Type | Rules |
|---|---|---|
| `id` | INTEGER PK | |
| `creditMemoId` | INTEGER FK | → `credit_memos.id` |
| `invoiceId` | INTEGER FK | → `invoices.id` |
| `amountApplied` | DECIMAL(12,2) | > 0 |

**Associations:** `Customer hasMany CreditMemo`, `CreditMemo hasMany CreditMemoLine`, `CreditMemo hasMany CreditApplication`, `Invoice hasMany CreditApplication`.

---

## Acceptance Criteria (Gherkin)

### US-11.1 — Issue a credit memo
#### Scenario: Credit for returned goods with tax
*   **Given** `INV-001042` charged 10 `MULCH` at `$4.50` with tax `8.250%`
*   **When** I issue a credit memo linked to `INV-001042` for 2 `MULCH` at `$4.50`, reason `RETURN`
*   **Then** `CM-000001` is saved with subtotal `$9.00`, tax `$0.74`, total `$9.74`

#### Scenario: Credit larger than the invoice
*   **Given** `INV-001050` total is `$90.00`
*   **When** I issue a linked credit of `$120.00`
*   **Then** the API returns `400` with `{ "message": "Credit is more than the invoice total still creditable ($90.00)." }`

#### Scenario: Void invoice cannot be credited
*   **Given** `INV-001043` is `VOID`
*   **When** I issue a credit memo linked to it
*   **Then** the API returns `400` with `{ "message": "Cannot credit a void invoice." }`

### US-11.2 — Apply a credit
#### Scenario: Apply a credit for a missed visit
*   **Given** `INV-001044` is `PARTIAL` with balance `$123.84`
*   **When** I issue `CM-000002` for `$50.00` (non-taxable, reason `SERVICE_ISSUE`) and click **Apply now**
*   **Then** `INV-001044` balance is `$73.84` and `CM-000002` is `APPLIED`

#### Scenario: Apply to another customer's invoice
*   **Given** `CM-000002` belongs to Oak Ridge
*   **When** I apply it to an invoice for `First Church`
*   **Then** the API returns `400` with `{ "message": "Credit and invoice must belong to the same customer." }`

### US-11.3 — Keep credit on account
#### Scenario: Credit on a paid invoice stays on account
*   **Given** `INV-001042` is `PAID`
*   **When** I issue `CM-000003` for `$20.00` linked to it
*   **Then** `CM-000003` is `OPEN` and Oak Ridge shows **Available credit $20.00**

### US-11.4 — Send and void credit memos
#### Scenario: Applied credit cannot be voided
*   **Given** `CM-000002` is applied to `INV-001044`
*   **When** I void `CM-000002`
*   **Then** the API returns `409` with `{ "message": "Unapply this credit before voiding." }`

#### Scenario: Unapply, then void
*   **When** I unapply `CM-000002` and then void it
*   **Then** `INV-001044` balance is back to `$123.84` and `CM-000002` is `VOID`

---

## Data Ownership & Isolation

| Rule | Requirement |
|---|---|
| **Same customer** | Credits apply only to invoices of the same customer. |
| **Write scope** | `ADMIN`, `BILLING`. |
| **Immutability** | Saved credit memos cannot be edited; only applied, unapplied, or voided. |

## API Requirements

| Method | Endpoint | Auth | Roles | Purpose |
|---|---|---|---|---|
| `GET` | `/invoicing/credit-memos?customerId=&status=` | Yes | All | List |
| `GET` | `/invoicing/credit-memos/:id` | Yes | All | Details with lines and applications |
| `POST` | `/invoicing/credit-memos` | Yes | ADMIN, BILLING | Create (optionally `applyTo`) |
| `POST` | `/invoicing/credit-memos/:id/apply` | Yes | ADMIN, BILLING | Apply to invoices |
| `DELETE` | `/invoicing/credit-applications/:id` | Yes | ADMIN, BILLING | Unapply |
| `POST` | `/invoicing/credit-memos/:id/void` | Yes | ADMIN, BILLING | Void |
| `GET` | `/invoicing/credit-memos/:id/pdf` | Yes | All | PDF |

**Create request** (`201`):
```json
{ "customerId": 1, "originalInvoiceId": 44, "issueDate": "2027-01-12", "reason": "SERVICE_ISSUE", "note": "Missed visit Jan 5",
  "lines": [ { "description": "Credit – missed mowing visit", "quantity": 1, "unitPrice": 50.00, "taxable": false } ],
  "applyTo": [ { "invoiceId": 44, "amount": 50.00 } ] }
```

## Screen Requirements

### [View: Credit Memos] — route `credit-memos`
*   Table: Number, Date, Customer, Original Invoice, Reason, Total, Remaining, Status. **+ New Credit Memo**.

### [View: Credit Memo Editor] — route `credit-memo-edit`
*   Customer, original invoice picker (customer's finalized invoices), reason, note, lines like the invoice editor, totals panel, **Apply now** switch. **Save**, **Cancel**.
*   From an invoice, **Credit Memo** opens this editor pre-filled with that invoice.

---

## Definition of Done

*   [ ] FR-001 – FR-010 implemented; SC-001 – SC-003 met
*   [ ] Reuses the shared totals module from Feature 7
*   [ ] Every Gherkin scenario has an automated test; `npm test` passes
*   [ ] Merged to `dev` through a pull request

## Out of Scope

*   Paying refunds to customers
*   Restocking inventory for returned products
