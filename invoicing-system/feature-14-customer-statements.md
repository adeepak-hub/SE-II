# Feature: Customer Statements

**Feature ID:** 14
**Branch pattern:** `feature/14-customer-statements`
**Status:** Draft
**Created:** 2026-12-10
**Author:** Amith Deepak
**Input:** A statement shows a customer everything that happened on their account in a period (invoices, payments, credits, late fees) with opening and closing balances, plus how much is current or overdue. Clerks print or email one statement, or send month-end statements to every customer who owes money.
**Depends on:** [Feature 5](feature-5-customer-management.md), [Feature 8](feature-8-invoice-lifecycle.md), [Feature 9](feature-9-invoice-pdf-email.md), [Feature 10](feature-10-payment-recording.md), [Feature 11](feature-11-credit-memos.md)
**Related:** [Feature 15](feature-15-reports-dashboard.md) (A/R aging uses the same buckets)

---

## User Stories

### US-14.1: Activity statement
**As a** billing clerk **I want to** produce a statement for a customer and date range **so that** they can see every charge and payment.
**Priority:** P1

### US-14.2: Open-item statement
**As a** billing clerk **I want to** produce a statement that lists only unpaid invoices with an aging summary **so that** the customer knows exactly what to pay.
**Priority:** P2

### US-14.3: Email or print
**As a** billing clerk **I want to** download the statement as a PDF or email it **so that** the customer gets it the way they prefer.
**Priority:** P1

### US-14.4: Month-end batch
**As a** billing clerk **I want to** email statements to every customer with a balance in one step **so that** month-end takes minutes, not hours.
**Priority:** P2

---

## Functional Requirements

- **FR-001**: An **activity** statement for `from`–`to` MUST show: opening balance on `from`, each finalized invoice (date, number, amount), payment (date, number, method, −amount), credit memo (date, number, −amount), and deleted/unapplied reversals in date order with a running balance, then the closing balance on `to`.
- **FR-002**: Opening balance = Σ invoice totals issued before `from` − Σ payments and credits dated before `from` (void invoices and deleted payments excluded).
- **FR-003**: An **open-item** statement MUST list invoices with `balanceDue > 0` as of the statement date with number, date, due date, total, and balance, plus available credit.
- **FR-004**: Both types MUST show an aging summary as of the statement date: **Current** (not yet due), **1–30**, **31–60**, **61–90**, **Over 90** days past due, and **Total due**.
- **FR-005**: The PDF uses the company header (Feature 3), customer bill-to, statement date, period, and payment instructions; Letter size, multiple pages when needed.
- **FR-006**: Email uses the customer's `email` and `ccEmail`, subject `Statement from <companyName> – <Month YYYY>`, PDF attached, logged as type `STATEMENT`.
- **FR-007**: The batch MUST let the clerk choose type, period, and a minimum balance (default `$0.01`), preview the list of customers and balances, untick customers, then send. Customers without email are listed separately for printing.
- **FR-008**: Statements are generated on request and not stored; only the email log is kept.
- **FR-009**: `ADMIN` and `BILLING` email statements; all roles may view and download.

## Assumptions

- Statements cover one customer; there are no parent/child accounts.
- The period is at most 24 months.

## Edge Cases

- `to` before `from` → `400` `"End date must be on or after start date."`
- Period longer than 24 months → `400` `"Statement period can be at most 24 months."`
- Customer with no activity and zero balance → statement shows **"No activity in this period."** and balance `$0.00`.
- Customer with only credit (negative balance) → closing balance shown as `($20.00) credit`.
- Batch with 0 matching customers → **Send** disabled with **"No customers match."**

## Success Criteria

- **SC-001**: Closing balance on a statement equals the customer's balance in Feature 5 on that date in 100% of tests.
- **SC-002**: A 200-customer batch is queued in under 1 minute.
- **SC-003**: Every Gherkin scenario has at least one automated test.

---

## Key Entities

- **Statement** (calculated, not stored): a customer's account activity and balances for a period.
- **Aging Bucket**: a range of days past due used to group balances.

## Initial Data Model

No new tables. Statements are built from `invoices`, `payments`, `payment_applications`, `credit_memos`, and `credit_applications`. Email sends use `email_log` (Feature 9).

**Statement JSON shape** (API response):
| Field | Type |
|---|---|
| `customer` | id, number, name, bill-to |
| `type` | `ACTIVITY` or `OPEN_ITEM` |
| `from`, `to`, `statementDate` | DATE |
| `openingBalance`, `closingBalance` | DECIMAL(12,2) |
| `lines[]` | date, kind (`INVOICE`,`PAYMENT`,`CREDIT`), number, amount, runningBalance |
| `aging` | current, d1to30, d31to60, d61to90, over90, total |

---

## Acceptance Criteria (Gherkin)

### US-14.1 — Activity statement
#### Scenario: January statement
*   **Given** Oak Ridge owed `$223.84` on `2027-01-01` (`INV-001042`)
*   **And** in January: `INV-001050` `$90.00` on Jan 5, payment `PMT-000003` `$223.84` on Jan 12, credit `CM-000004` `$10.00` on Jan 20
*   **When** I create an activity statement for `2027-01-01` to `2027-01-31`
*   **Then** it shows opening balance `$223.84`, the three lines in date order with running balances `$313.84`, `$90.00`, `$80.00`, and closing balance `$80.00`

#### Scenario: Void invoices are excluded
*   **Given** `INV-001043` was voided
*   **When** I create a statement covering its date
*   **Then** `INV-001043` is not listed and does not change any balance

#### Scenario: Bad date range
*   **When** I request `from` `2027-02-01` and `to` `2027-01-01`
*   **Then** the API returns `400` with `{ "message": "End date must be on or after start date." }`

### US-14.2 — Open-item statement
#### Scenario: Aging buckets
*   **Given** today is `2027-03-15` and Oak Ridge has open balances `$80.00` due `2027-02-04` and `$45.00` due `2027-04-01`
*   **When** I create an open-item statement
*   **Then** the aging shows Current `$45.00`, 31–60 `$80.00`, Total due `$125.00`

### US-14.3 — Email or print
#### Scenario: Email a statement
*   **When** I click **Email Statement** for Oak Ridge for January 2027
*   **Then** Oak Ridge receives **"Statement from Acme Lawn Care – January 2027"** with the PDF attached
*   **And** the email log shows type `STATEMENT`

#### Scenario: Viewer can download but not email
*   **Given** I am signed in as `VIEWER`
*   **When** I download the statement PDF, then `POST /invoicing/customers/1/statement/email`
*   **Then** the download works and the email request returns `403`

### US-14.4 — Month-end batch
#### Scenario: Batch skips customers without a balance
*   **Given** 12 customers owe money and 30 owe nothing
*   **When** I run the month-end batch with minimum balance `$0.01`
*   **Then** the preview lists 12 customers and sending queues 12 statement emails

#### Scenario: Customers without email are listed for printing
*   **Given** one of the 12 has no email
*   **When** I preview the batch
*   **Then** that customer is in a **Print instead** list with a **Download PDFs** button

---

## Data Ownership & Isolation

| Rule | Requirement |
|---|---|
| **One customer per statement** | A statement never includes another customer's records. |
| **Write scope** | `ADMIN`, `BILLING` send emails. |
| **Read scope** | All roles view and download. |

## API Requirements

| Method | Endpoint | Auth | Roles | Purpose |
|---|---|---|---|---|
| `GET` | `/invoicing/customers/:id/statement?type=&from=&to=` | Yes | All | Statement JSON |
| `GET` | `/invoicing/customers/:id/statement/pdf?type=&from=&to=` | Yes | All | Statement PDF |
| `POST` | `/invoicing/customers/:id/statement/email` | Yes | ADMIN, BILLING | Email one statement |
| `POST` | `/invoicing/statements/batch/preview` | Yes | ADMIN, BILLING | Customers and balances for a batch |
| `POST` | `/invoicing/statements/batch/send` | Yes | ADMIN, BILLING | Queue emails for chosen customers |

## Screen Requirements

### [Dialog: Customer Statement] — from Customer Account
*   Type (Activity / Open items), period presets (This month, Last month, Custom), **Preview**, **Download PDF**, **Email**.

### [View: Month-End Statements] — route `statements`
*   Type, period, minimum balance; **Preview** table with checkbox, customer, email, balance; **Print instead** list; **Send Statements** with count.

---

## Definition of Done

*   [ ] FR-001 – FR-009 implemented; SC-001 – SC-003 met
*   [ ] Aging buckets implemented once and shared with Feature 15
*   [ ] Every Gherkin scenario has an automated test; `npm test` passes
*   [ ] Merged to `dev` through a pull request

## Out of Scope

*   Statements with remittance slips cut from the page
*   Customer portal to view statements online
