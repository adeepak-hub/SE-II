# Feature: Reports & Dashboard

**Feature ID:** 15
**Branch pattern:** `feature/15-reports-dashboard`
**Status:** Draft
**Created:** 2026-12-10
**Author:** Amith Deepak
**Input:** The owner and bookkeeper need to see at a glance what is owed, what is late, and what came in, and to run standard reports (A/R aging, sales by customer and item, sales tax, payments received) for any date range and export them to CSV for the accountant.
**Depends on:** [Feature 8](feature-8-invoice-lifecycle.md), [Feature 10](feature-10-payment-recording.md), [Feature 11](feature-11-credit-memos.md), [Feature 14](feature-14-customer-statements.md)
**Related:** [Feature 12](feature-12-recurring-invoices.md), [Feature 13](feature-13-overdue-reminders-late-fees.md) (dashboard alerts)

---

## User Stories

### US-15.1: Dashboard
**As the** owner **I want** a home page with money owed, money overdue, invoiced and collected this month, and things that need attention **so that** I know where the business stands every morning.
**Priority:** P1

### US-15.2: A/R aging report
**As the** owner **I want** an aging report by customer **so that** I know who to call first.
**Priority:** P1

### US-15.3: Sales reports
**As the** owner **I want** sales by customer and by product/service for a period **so that** I see where revenue comes from.
**Priority:** P2

### US-15.4: Sales tax report
**As the** bookkeeper **I want** taxable sales and tax charged by tax rate for a period **so that** I can file sales tax.
**Priority:** P1

### US-15.5: Payments received and export
**As the** bookkeeper **I want** a list of payments received by method and every report as CSV **so that** I can match deposits and give data to the accountant.
**Priority:** P2

---

## Functional Requirements

- **FR-001**: The dashboard MUST show cards: **Outstanding** (Σ `balanceDue` of `SENT`/`PARTIAL`), **Overdue** (amount and count), **Invoiced this month** (Σ totals finalized this month), **Collected this month** (Σ payments dated this month), and **Available credit** (Σ unapplied payments and open credits).
- **FR-002**: The dashboard MUST show a 12-month bar chart of invoiced vs collected, the 5 largest overdue invoices, and alerts: recurring drafts to review (Feature 12), failed emails (Feature 9), customers that could not be reminded (Feature 13).
- **FR-003**: **A/R Aging** as of a date: one row per customer with a balance, columns Current, 1–30, 31–60, 61–90, Over 90, Total, using the buckets from Feature 14; sorted by Total descending; grand totals row.
- **FR-004**: **Sales by Customer** and **Sales by Item** for a date range use finalized, non-void invoices by `issueDate`, minus credit memos by `issueDate`: columns quantity (items only), net sales (before tax), and percent of total.
- **FR-005**: **Sales Tax** for a date range: per tax rate, taxable sales, non-taxable sales, tax charged, tax credited (credit memos), and net tax; exempt sales listed separately with customer exempt numbers.
- **FR-006**: **Payments Received** for a date range: date, payment number, customer, method, reference, amount; subtotals by method; deleted payments excluded (with a toggle to show them).
- **FR-007**: Every report MUST have date range presets (This month, Last month, This quarter, This year, Custom), screen view, and **Export CSV** with the same rows and columns.
- **FR-008**: Report numbers MUST match the underlying records to the cent; reports use the same totals and aging helpers as Features 7 and 14.
- **FR-009**: All roles can view reports and the dashboard; alerts that need action link to the right screen.

## Assumptions

- Reports are on an accrual basis (by invoice date), which matches how the business files sales tax; payments received is the cash view.
- Data size: up to 20,000 invoices a year.

## Edge Cases

- Range with no data → table shows **"No data for this period."** and the CSV has only the header row.
- `to` before `from` → `400` `"End date must be on or after start date."`
- Void invoices → excluded from all sales and tax totals.
- Late fee lines → counted in sales as item `Late fee` and as non-taxable.
- Credit memo in a later month than its invoice → reduces sales and tax in the credit memo's month.

## Success Criteria

- **SC-001**: Dashboard loads in under 2 seconds with 20,000 invoices.
- **SC-002**: Sales Tax report totals equal Σ invoice `taxTotal` − Σ credit memo `taxTotal` for the period in 100% of tests.
- **SC-003**: A/R Aging grand total equals the Dashboard **Outstanding** card on the same date.
- **SC-004**: Every Gherkin scenario has at least one automated test.

---

## Key Entities

- **Report** (calculated): a read-only summary of invoices, payments, and credits for a period.
- **Dashboard Alert** (calculated): something that needs a person's attention.

## Initial Data Model

No new tables. Reports are SQL queries over `invoices`, `invoice_lines`, `payments`, `payment_applications`, `credit_memos`, `credit_memo_lines`, `credit_applications`, `customers`, `items`, `tax_rates`, `recurring_runs`, and `email_log`.

**Indexes added for reporting:** `invoices(status, issueDate)`, `invoices(customerId, status)`, `invoices(dueDate)`, `payments(paymentDate)`, `credit_memos(issueDate)`.

---

## Acceptance Criteria (Gherkin)

### US-15.1 — Dashboard
#### Scenario: Dashboard cards
*   **Given** open invoices with balances `$45.00` (not due), `$200.00` (10 days late), and `$80.00` (39 days late)
*   **When** I open the Dashboard
*   **Then** **Outstanding** shows `$325.00` and **Overdue** shows `$280.00 (2 invoices)`

#### Scenario: Alerts link to work
*   **Given** one recurring draft is waiting and one email failed
*   **When** I open the Dashboard
*   **Then** I see **"1 recurring draft to review"** and **"1 email failed"**, each linking to the list

### US-15.2 — A/R aging report
#### Scenario: Aging by customer
*   **Given** as of `2027-03-15` Oak Ridge has `$45.00` current and `$80.00` 39 days late, and First Church has `$200.00` 10 days late
*   **When** I run A/R Aging as of `2027-03-15`
*   **Then** First Church shows 1–30 `$200.00`, Oak Ridge shows Current `$45.00` and 31–60 `$80.00`
*   **And** the totals row shows Current `$45.00`, 1–30 `$200.00`, 31–60 `$80.00`, Total `$325.00`

### US-15.3 — Sales reports
#### Scenario: Sales by item excludes void invoices
*   **Given** in January `MOW-S` was billed `$180.00` on `INV-001050` and `$45.00` on void `INV-001051`
*   **When** I run Sales by Item for January
*   **Then** `MOW-S` shows `$180.00`

### US-15.4 — Sales tax report
#### Scenario: Tax charged minus tax credited
*   **Given** in December `INV-001042` charged tax `$3.34` on `$40.50` taxable sales at `Edmond OK 8.250%`
*   **And** `CM-000001` credited tax `$0.74` on `$9.00`
*   **When** I run Sales Tax for December 2026
*   **Then** `Edmond OK 8.250%` shows taxable sales `$31.50`, tax charged `$3.34`, tax credited `$0.74`, net tax `$2.60`

#### Scenario: Bad date range
*   **When** I run a report from `2027-02-01` to `2027-01-01`
*   **Then** the API returns `400` with `{ "message": "End date must be on or after start date." }`

### US-15.5 — Payments received and export
#### Scenario: Subtotals by method
*   **Given** in January checks of `$223.84` and `$600.00` and a card payment of `$90.00`
*   **When** I run Payments Received for January
*   **Then** CHECK subtotal is `$823.84`, CARD subtotal is `$90.00`, and the total is `$913.84`

#### Scenario: CSV matches the screen
*   **When** I click **Export CSV** on the Payments Received report
*   **Then** the file `payments-received-2027-01-01-to-2027-01-31.csv` has the same rows and totals as the screen

---

## Data Ownership & Isolation

| Rule | Requirement |
|---|---|
| **Read scope** | All roles. |
| **Write scope** | None; reports are read-only. |
| **Exports** | CSV contains only the columns shown on screen; no internal memos or user passwords. |

## API Requirements

| Method | Endpoint | Auth | Roles | Purpose |
|---|---|---|---|---|
| `GET` | `/invoicing/dashboard` | Yes | All | Cards, chart data, top overdue, alerts |
| `GET` | `/invoicing/reports/ar-aging?asOf=&format=` | Yes | All | A/R aging (`format=csv` for export) |
| `GET` | `/invoicing/reports/sales-by-customer?from=&to=&format=` | Yes | All | Sales by customer |
| `GET` | `/invoicing/reports/sales-by-item?from=&to=&format=` | Yes | All | Sales by item |
| `GET` | `/invoicing/reports/sales-tax?from=&to=&format=` | Yes | All | Sales tax |
| `GET` | `/invoicing/reports/payments?from=&to=&method=&format=` | Yes | All | Payments received |

**Dashboard response** (`200`):
```json
{ "outstanding": "325.00", "overdue": { "amount": "280.00", "count": 2 }, "invoicedThisMonth": "1250.00", "collectedThisMonth": "913.84",
  "availableCredit": "20.00", "chart": [ { "month": "2027-01", "invoiced": "1250.00", "collected": "913.84" } ],
  "alerts": [ { "type": "RECURRING_DRAFTS", "count": 1, "link": "/invoices?status=DRAFT&recurring=true" } ] }
```

## Screen Requirements

### [View: Dashboard] — route `home`
*   Five cards across the top, 12-month bar chart (invoiced vs collected), **Top overdue** table (customer, invoice, days late, balance, **Send Reminder**), alerts panel.

### [View: Reports] — route `reports`
*   Report list on the left; on the right the selected report with date presets, **Run**, results table with totals row, and **Export CSV**.

---

## Definition of Done

*   [ ] FR-001 – FR-009 implemented; SC-001 – SC-004 met
*   [ ] Report queries tested against a seeded data set with hand-checked totals
*   [ ] Every Gherkin scenario has an automated test; `npm test` passes
*   [ ] Merged to `dev` through a pull request

## Out of Scope

*   Profit and loss, balance sheet, or other full accounting reports
*   Scheduled report emails
*   Custom report builder
