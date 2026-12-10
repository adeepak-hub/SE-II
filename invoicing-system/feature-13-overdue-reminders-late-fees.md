# Feature: Overdue Reminders & Late Fees

**Feature ID:** 13
**Branch pattern:** `feature/13-overdue-reminders-late-fees`
**Status:** Draft
**Created:** 2026-12-10
**Author:** Amith Deepak
**Input:** Customers who pay late get polite reminder emails on a set schedule, and the business can charge a one-time late fee after a grace period. The owner sets the rules once; clerks can send a reminder by hand, turn reminders off for a customer, or waive a fee.
**Depends on:** [Feature 3](feature-3-company-settings.md), [Feature 8](feature-8-invoice-lifecycle.md), [Feature 9](feature-9-invoice-pdf-email.md)
**Related:** [Feature 15](feature-15-reports-dashboard.md) (overdue list and aging)

---

## User Stories

### US-13.1: Reminder rules
**As an** admin **I want to** choose when reminders go out (for example 3 days before due, and 7, 14, and 30 days after) **so that** customers are reminded without me doing it by hand.
**Priority:** P1

### US-13.2: Automatic reminders
**As the** owner **I want** reminder emails sent automatically for unpaid invoices **so that** we get paid sooner.
**Priority:** P1

### US-13.3: Manual reminder and opt-out
**As a** billing clerk **I want to** send a reminder now, or stop reminders for a customer who has a payment plan **so that** follow-up fits the situation.
**Priority:** P2

### US-13.4: Late fees
**As an** admin **I want** a late fee added once after a grace period, as a flat amount or a percent of the balance **so that** late payment has a cost.
**Priority:** P2

### US-13.5: Waive a late fee
**As a** billing clerk **I want to** waive a late fee **so that** I can keep good customers happy.
**Priority:** P3

---

## Functional Requirements

- **FR-001**: Reminder settings (admin only): `remindersEnabled`, `reminderDays` (up to 6 whole numbers from −14 to 90; negative means before the due date, 0 the due date), and the reminder subject/body templates.
- **FR-002**: The 06:00 daily job MUST email a reminder for each `SENT` or `PARTIAL` invoice with `balanceDue > 0` when `today − dueDate` equals a value in `reminderDays`, unless reminders are off for that customer or company.
- **FR-003**: Each invoice gets at most one automatic reminder per reminder day (unique `invoiceId` + `reminderDay`).
- **FR-004**: Reminder emails attach the current invoice PDF and show the balance due and days overdue. Each is logged (Feature 9, type `REMINDER`) and added to invoice history.
- **FR-005**: A clerk MAY send a manual reminder at any time for an invoice with a balance; manual reminders do not count against FR-003.
- **FR-006**: Customers have `remindersOff` (Feature 5 field added here); when true, automatic reminders and late fees are skipped.
- **FR-007**: Late fee settings (admin only): `lateFeeType` (`NONE`, `FLAT`, `PERCENT`), `lateFeeValue` (flat 0.01–500.00 or percent 0.01–10.00), `lateFeeGraceDays` (0–60).
- **FR-008**: The daily job MUST add a late fee **once** per invoice when days overdue > `lateFeeGraceDays` and `balanceDue > 0`: a non-taxable line `Late fee` (`isLateFee = true`), amount = flat value or `round(balanceDue × percent / 100, 2)`; totals and balance are recalculated and history is written.
- **FR-009**: Waiving removes the late fee line and recalculates totals; allowed only while `balanceDue` ≥ the fee amount (otherwise issue a credit memo, Feature 11). Waived invoices never get another late fee.
- **FR-010**: `ADMIN` changes settings; `ADMIN` and `BILLING` send manual reminders, change opt-out, and waive fees.

## Assumptions

- Late fees are allowed by the business's customer agreements; the amounts are set by the owner.
- Days overdue are counted in whole days in the company time zone.

## Edge Cases

- Invoice paid the day before a reminder day → no reminder is sent.
- Customer with no email → reminder skipped and listed on the dashboard as **"Could not remind: no email"**.
- `reminderDays` with a duplicate value (`7, 7`) → `400` `"Reminder days must be different."`
- Percent fee on a tiny balance (`$0.50 × 1.5% = $0.01`) → fee is `$0.01`; a fee that rounds to `$0.00` is not added.
- Fee settings changed after a fee was added → existing fees stay; new fees use the new settings.

## Success Criteria

- **SC-001**: In a simulated 90 days, every unpaid invoice gets exactly one reminder per configured day and at most one late fee.
- **SC-002**: Paid, void, and opted-out invoices get 0 reminders and 0 fees in tests.
- **SC-003**: Every Gherkin scenario has at least one automated test (clock and SMTP mocked).

---

## Key Entities

- **Reminder Settings / Late Fee Settings**: fields added to Company Settings.
- **Invoice Reminder**: a record that a reminder was sent for an invoice on a reminder day.

## Initial Data Model

### `company_settings` (added fields)
| Field | Type | Rules |
|---|---|---|
| `remindersEnabled` | BOOLEAN | Default `true` |
| `reminderDays` | JSON | e.g. `[-3, 7, 14, 30]` |
| `reminderSubject`, `reminderBody` | VARCHAR | Templates with `{invoiceNumber}`, `{balanceDue}`, `{daysOverdue}` |
| `lateFeeType` | ENUM(`NONE`,`FLAT`,`PERCENT`) | Default `NONE` |
| `lateFeeValue` | DECIMAL(8,2) | See FR-007 |
| `lateFeeGraceDays` | TINYINT | 0–60 |

### `customers` (added field)
| Field | Type | Rules |
|---|---|---|
| `remindersOff` | BOOLEAN | Default `false` |

### `invoices` (added fields)
| Field | Type | Rules |
|---|---|---|
| `lateFeeAppliedAt` | DATETIME | Nullable |
| `lateFeeWaived` | BOOLEAN | Default `false` |

### `invoice_reminders`
| Field | Type | Rules |
|---|---|---|
| `id` | INTEGER PK | |
| `invoiceId` | INTEGER FK | → `invoices.id` |
| `reminderDay` | SMALLINT | Null for manual |
| `emailLogId` | INTEGER FK | → `email_log.id` |
| `sentAt` | DATETIME | |
| Unique | (`invoiceId`, `reminderDay`) | For automatic reminders |

---

## Acceptance Criteria (Gherkin)

### US-13.1 — Reminder rules
#### Scenario: Admin sets reminder days
*   **Given** I am signed in as `ADMIN`
*   **When** I set reminder days to `-3, 7, 14, 30`
*   **Then** the API returns `200` and the settings show those four days

#### Scenario: Invalid reminder days
*   **When** I set reminder days to `7, 7, 200`
*   **Then** the API returns `400` with `{ "message": "Reminder days must be different." }`

### US-13.2 — Automatic reminders
#### Scenario: Seven-day overdue reminder
*   **Given** `INV-001042` was due `2027-01-09` with balance `$223.84` and reminder days include `7`
*   **When** the daily job runs on `2027-01-16`
*   **Then** Oak Ridge is emailed **"Reminder: Invoice INV-001042 is 7 days overdue"** with the PDF attached
*   **And** running the job again that day sends nothing more

#### Scenario: Paid invoices are not reminded
*   **Given** `INV-001042` was paid on `2027-01-15`
*   **When** the job runs on `2027-01-16`
*   **Then** no reminder is sent for `INV-001042`

### US-13.3 — Manual reminder and opt-out
#### Scenario: Customer opted out
*   **Given** customer `First Church` has reminders off
*   **When** the job runs on a reminder day for its overdue invoice
*   **Then** no reminder is sent and no late fee is added

#### Scenario: Manual reminder
*   **When** I click **Send Reminder** on `INV-001044`
*   **Then** a reminder email is sent and the history shows `Reminder sent by Pat Lee`

### US-13.4 — Late fees
#### Scenario: Percent late fee after grace period
*   **Given** late fee `PERCENT` `1.5` with grace `10` days
*   **And** `INV-001044` was due `2027-01-20` with balance `$123.84`
*   **When** the job runs on `2027-01-31`
*   **Then** a `Late fee` line of `$1.86` is added and the balance is `$125.70`
*   **And** the job on `2027-02-01` adds no second fee

#### Scenario: Within grace period
*   **When** the job runs on `2027-01-30` (10 days overdue)
*   **Then** no late fee is added

### US-13.5 — Waive a late fee
#### Scenario: Waive a fee
*   **Given** `INV-001044` has a `$1.86` late fee and balance `$125.70`
*   **When** I click **Waive Late Fee**
*   **Then** the balance is `$123.84`, the history shows `Late fee waived`, and no new fee is ever added to this invoice

#### Scenario: Viewer cannot waive
*   **Given** I am signed in as `VIEWER`
*   **When** I `POST /invoicing/invoices/44/waive-late-fee`
*   **Then** the API returns `403`

---

## Data Ownership & Isolation

| Rule | Requirement |
|---|---|
| **Settings** | `ADMIN` only. |
| **Actions** | `ADMIN`, `BILLING` send manual reminders, opt customers out, and waive fees. |
| **Audit** | Every automatic reminder and fee is in invoice history with "System" as the user. |

## API Requirements

| Method | Endpoint | Auth | Roles | Purpose |
|---|---|---|---|---|
| `GET` | `/invoicing/settings/collections` | Yes | All | Reminder and late fee settings |
| `PUT` | `/invoicing/settings/collections` | Yes | ADMIN | Update settings |
| `POST` | `/invoicing/invoices/:id/remind` | Yes | ADMIN, BILLING | Manual reminder |
| `POST` | `/invoicing/invoices/:id/waive-late-fee` | Yes | ADMIN, BILLING | Waive fee |
| `PUT` | `/invoicing/customers/:id/reminders` | Yes | ADMIN, BILLING | `{ "remindersOff": true }` |

## Screen Requirements

### [View: Company Settings — Collections tab] (ADMIN)
*   Reminders on/off, reminder days as chips with **+ Add day**, subject and body templates with placeholder help.
*   Late fee type (radio), value, grace days, and an example line **"A $100.00 balance 11 days late gets a $1.50 fee."**

### [View: Invoice Detail]
*   **Send Reminder** button for invoices with a balance; red **Late fee $X** chip with **Waive** link.

### [View: Customer Account]
*   **Reminders** switch in Details.

---

## Definition of Done

*   [ ] FR-001 – FR-010 implemented; SC-001 – SC-003 met
*   [ ] Daily job is idempotent and covered by clock-mocked tests
*   [ ] Every Gherkin scenario has an automated test; `npm test` passes
*   [ ] Merged to `dev` through a pull request

## Out of Scope

*   Monthly compounding finance charges
*   Collections agency exports
*   Text message (SMS) reminders
