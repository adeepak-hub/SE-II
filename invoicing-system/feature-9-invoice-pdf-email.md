# Feature: Invoice PDF & Email Delivery

**Feature ID:** 9
**Branch pattern:** `feature/9-invoice-pdf-email`
**Status:** Draft
**Created:** 2026-12-10
**Author:** Amith Deepak
**Input:** Each finalized invoice can be downloaded or printed as a PDF and emailed to the customer with the PDF attached. The clerk can edit the message, add a CC, resend later, and see whether each email was sent or failed.
**Depends on:** [Feature 3](feature-3-company-settings.md), [Feature 5](feature-5-customer-management.md), [Feature 8](feature-8-invoice-lifecycle.md)
**Related:** Email is also used by [Feature 10](feature-10-payment-recording.md) (receipts), [Feature 13](feature-13-overdue-reminders-late-fees.md), [Feature 14](feature-14-customer-statements.md)

---

## User Stories

### US-9.1: Download or print a PDF
**As a** staff member **I want to** download an invoice as a PDF **so that** I can print it or attach it myself.
**Priority:** P1

### US-9.2: Email an invoice
**As a** billing clerk **I want to** email the invoice to the customer with the PDF attached **so that** they can pay it.
**Priority:** P1

### US-9.3: Resend and see delivery status
**As a** billing clerk **I want to** resend an invoice and see when each email was sent or if it failed **so that** I can tell customers exactly what happened.
**Priority:** P2

---

## Functional Requirements

- **FR-001**: The PDF MUST be Letter size and show: company snapshot header and logo, **INVOICE** title, invoice number, issue date, due date, terms, PO number, bill-to snapshot, lines (description, quantity, unit, price, discount, amount), subtotal, tax (name and rate), total, payments and credits applied, **Balance Due**, notes, and payment instructions.
- **FR-002**: Draft PDFs MUST show a **DRAFT** watermark and no number; void PDFs MUST show a **VOID** watermark.
- **FR-003**: The PDF of a finalized invoice MUST be generated from its stored data and snapshots, so it looks the same every time (except the payments and balance section).
- **FR-004**: Email MUST go to the customer `email`, plus `ccEmail` if set, plus up to 3 extra addresses the clerk types.
- **FR-005**: The default subject is `Invoice <number> from <companyName>`; the default body includes the customer name, total, due date, and payment instructions. The clerk may edit both before sending (subject up to 150 characters, body up to 5,000).
- **FR-006**: Emailing a `DRAFT` MUST first finalize it (Feature 8) in the same request; if finalizing fails, nothing is sent.
- **FR-007**: Email is sent through the company's SMTP server; each attempt is logged with recipients, time, and result (`SENT` or `FAILED` with the error message). Failed sends are retried up to 3 times over 15 minutes.
- **FR-008**: Emailing a `VOID` invoice MUST be blocked (`409` `"Void invoices cannot be emailed."`).
- **FR-009**: `ADMIN` and `BILLING` send email; all roles can download PDFs.

## Assumptions

- SMTP host, port, user, and password are set in the server `.env` file, not in the UI.
- Customers pay outside the system (check, card by phone, bank transfer); there is no online payment link in this version.

## Edge Cases

- Customer has no email → **Send** is disabled with **"Add an email to this customer first."**; PDF download still works.
- Extra address `bob@` (invalid) → `400` `"Enter a valid email address."`
- SMTP server down → the log shows `FAILED`, the invoice stays `SENT`, and the user sees **"Email could not be sent. It will retry automatically."**
- A 100-line invoice → the PDF continues onto more pages with the header repeated and page numbers `Page 2 of 3`.

## Success Criteria

- **SC-001**: PDF generation takes under 2 seconds for a 100-line invoice.
- **SC-002**: The PDF totals match the invoice record in 100% of tests.
- **SC-003**: Every email attempt appears in the email log.
- **SC-004**: Every Gherkin scenario has at least one automated test (SMTP mocked).

---

## Key Entities

- **Email Log**: one email attempt for an invoice, reminder, receipt, or statement.

## Initial Data Model

### `email_log`
| Field | Type | Rules |
|---|---|---|
| `id` | INTEGER PK | |
| `type` | ENUM(`INVOICE`,`RECEIPT`,`REMINDER`,`STATEMENT`) | |
| `invoiceId` | INTEGER FK | Nullable (statements) |
| `customerId` | INTEGER FK | → `customers.id` |
| `toAddresses` | VARCHAR(500) | Comma-separated |
| `subject` | VARCHAR(150) | |
| `status` | ENUM(`QUEUED`,`SENT`,`FAILED`) | |
| `attempts` | TINYINT | 0–3 |
| `error` | VARCHAR(500) | Nullable |
| `sentBy` | INTEGER FK | Null for scheduled jobs |
| `sentAt` | DATETIME | Nullable |

---

## Acceptance Criteria (Gherkin)

### US-9.1 — Download or print a PDF
#### Scenario: Download a finalized invoice
*   **Given** `INV-001042` is `SENT` with total `$223.84`
*   **When** I click **Download PDF**
*   **Then** I get `INV-001042.pdf` showing **Balance Due $223.84** and the company logo

#### Scenario: Draft PDF has a watermark
*   **Given** a `DRAFT` invoice
*   **When** I click **Preview**
*   **Then** the PDF shows a **DRAFT** watermark and no invoice number

### US-9.2 — Email an invoice
#### Scenario: Finalize and send in one step
*   **Given** a `DRAFT` for Oak Ridge (`board@oakridge.test`)
*   **When** I click **Finalize & Send** and keep the default message
*   **Then** the invoice becomes `INV-001042`
*   **And** an email with subject `Invoice INV-001042 from Acme Lawn Care` and `INV-001042.pdf` attached is sent to `board@oakridge.test`
*   **And** the history shows `Emailed to board@oakridge.test`

#### Scenario: Customer has no email
*   **Given** customer `Walk-in` has no email
*   **When** I open the Send dialog
*   **Then** **Send** is disabled and I see **"Add an email to this customer first."**

#### Scenario: Invalid extra address
*   **When** I add `bob@` as an extra recipient
*   **Then** the API returns `400` with `{ "message": "Enter a valid email address." }`

#### Scenario: Void invoice cannot be emailed
*   **Given** `INV-001043` is `VOID`
*   **When** I `POST /invoicing/invoices/43/email`
*   **Then** the API returns `409` with `{ "message": "Void invoices cannot be emailed." }`

### US-9.3 — Resend and see delivery status
#### Scenario: Failed send is logged and retried
*   **Given** the SMTP server refuses connections
*   **When** I send `INV-001042`
*   **Then** I see **"Email could not be sent. It will retry automatically."**
*   **And** the email log shows `FAILED` with 1 attempt

#### Scenario: Resend after the customer lost the email
*   **Given** `INV-001042` was emailed on `2026-12-10`
*   **When** I click **Resend** on `2026-12-20`
*   **Then** a second email is sent and the log shows both dates

---

## Data Ownership & Isolation

| Rule | Requirement |
|---|---|
| **Recipients** | Only the customer's addresses and addresses typed by the user; never other customers. |
| **Write scope** | `ADMIN`, `BILLING` send. |
| **Secrets** | SMTP credentials are only in `.env`; never returned by the API. |

## API Requirements

| Method | Endpoint | Auth | Roles | Purpose |
|---|---|---|---|---|
| `GET` | `/invoicing/invoices/:id/pdf` | Yes | All | Download PDF (`application/pdf`) |
| `GET` | `/invoicing/invoices/:id/email-preview` | Yes | ADMIN, BILLING | Default subject, body, recipients |
| `POST` | `/invoicing/invoices/:id/email` | Yes | ADMIN, BILLING | Send (finalizes drafts first) |
| `GET` | `/invoicing/email-log?invoiceId=&customerId=&status=` | Yes | All | Email history |

**Send request** (`202`):
```json
{ "to": ["board@oakridge.test"], "extra": ["treasurer@oakridge.test"], "subject": "Invoice INV-001042 from Acme Lawn Care", "body": "Hi Oak Ridge HOA, ..." }
```

## Screen Requirements

### [Dialog: Send Invoice]
*   To (read-only customer email and CC), extra recipients (chips, up to 3), subject, body (multi-line), **Attach PDF** shown as a file chip. **Send**, **Cancel**.

### [View: Invoice Detail — Emails tab]
*   Table: Date, To, Subject, Status chip (Sent / Failed / Queued), Error. **Resend** button.

---

## Definition of Done

*   [ ] FR-001 – FR-009 implemented; SC-001 – SC-004 met
*   [ ] PDF layout reviewed against a printed Letter page
*   [ ] Every Gherkin scenario has an automated test; `npm test` passes
*   [ ] Merged to `dev` through a pull request

## Out of Scope

*   Online "Pay now" links and card processing
*   Read receipts or open tracking
*   Mailing paper invoices through a print service
