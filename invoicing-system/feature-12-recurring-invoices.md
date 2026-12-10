# Feature: Recurring Invoices

**Feature ID:** 12
**Branch pattern:** `feature/12-recurring-invoices`
**Status:** Draft
**Created:** 2026-12-10
**Author:** Amith Deepak
**Input:** Many customers are billed the same amount on a schedule (monthly lawn contract, quarterly maintenance). The clerk sets up a recurring schedule once; the system creates each invoice on its date and either emails it automatically or leaves it as a draft to review.
**Depends on:** [Feature 7](feature-7-draft-invoices.md), [Feature 8](feature-8-invoice-lifecycle.md), [Feature 9](feature-9-invoice-pdf-email.md)
**Related:** [Feature 5](feature-5-customer-management.md)

---

## User Stories

### US-12.1: Set up a schedule
**As a** billing clerk **I want to** set up a recurring invoice with lines, frequency, start date, and optional end **so that** regular customers are billed without me remembering.
**Priority:** P1

### US-12.2: Automatic creation
**As a** billing clerk **I want** invoices created on each scheduled date, and either sent automatically or saved as drafts **so that** I control what goes out.
**Priority:** P1

### US-12.3: Pause, edit, or end a schedule
**As a** billing clerk **I want to** pause, change, or end a schedule **so that** billing follows contract changes.
**Priority:** P2

### US-12.4: See what was created
**As a** billing clerk **I want to** see every invoice a schedule created and the next run date **so that** I can check it is working.
**Priority:** P2

---

## Functional Requirements

- **FR-001**: A schedule MUST have `customerId` (active), `name`, `frequency` (`WEEKLY`, `MONTHLY`, `QUARTERLY`, `YEARLY`), `startDate` (today or later), 1–100 template lines (same fields as invoice lines), and `mode` (`DRAFT` or `AUTO_SEND`).
- **FR-002**: The schedule MAY end on an `endDate` or after `maxOccurrences` (1–120); otherwise it runs until ended.
- **FR-003**: A daily job at **06:00** company time (Feature 3) MUST create an invoice for every active schedule whose `nextRunDate` ≤ today, then move `nextRunDate` forward by one period.
- **FR-004**: Created invoices use the run date as `issueDate`, the customer's **current** terms and tax rate, and the template lines as saved (template prices do not follow catalog price changes). `mode = AUTO_SEND` finalizes and emails (Features 8, 9); `mode = DRAFT` leaves a draft and notifies billing users on the dashboard.
- **FR-005**: Monthly, quarterly, and yearly schedules keep the start day of month; if a month is shorter, the last day of that month is used (Jan 31 → Feb 28 → Mar 31).
- **FR-006**: If the job did not run on a date (server down), the next run MUST create one invoice for each missed date, oldest first, each with its scheduled issue date.
- **FR-007**: If the customer is inactive or has no email in `AUTO_SEND` mode, the run MUST create a draft instead and add a dashboard warning.
- **FR-008**: Pausing stops runs; resuming sets `nextRunDate` to the next scheduled date on or after today (paused dates are skipped, not back-billed).
- **FR-009**: Editing a schedule changes future invoices only. Ending a schedule sets `isActive = false`.
- **FR-010**: Each run MUST be logged with result (`CREATED`, `SENT`, `DRAFT_INSTEAD`, `FAILED`) and the invoice id.
- **FR-011**: `ADMIN` and `BILLING` manage schedules; `VIEWER` reads.

## Assumptions

- The server's scheduler (node-cron) runs inside the API process; only one API instance runs the job.
- A customer may have more than one schedule (for example mowing monthly and fertilizing quarterly).

## Edge Cases

- Start date in the past → `400` `"Start date must be today or later."`
- End date before start date → `400` `"End date must be after the start date."`
- Job runs twice on the same day (restart) → no duplicate invoice, because `nextRunDate` was already moved forward inside the same transaction.
- Email fails in `AUTO_SEND` → invoice stays `SENT` with a `FAILED` email log entry (Feature 9 retries).

## Success Criteria

- **SC-001**: 0 duplicate and 0 missing invoices in a simulated year of daily runs for 100 schedules.
- **SC-002**: Month-end dates are correct for every month of 2027 and leap-year February 2028.
- **SC-003**: Every Gherkin scenario has at least one automated test (clock mocked).

---

## Key Entities

- **Recurring Schedule**: the rules and template lines for repeat invoices.
- **Recurring Run**: one execution of a schedule on one date.

## Initial Data Model

### `recurring_schedules`
| Field | Type | Rules |
|---|---|---|
| `id` | INTEGER PK | |
| `customerId` | INTEGER FK | → `customers.id` |
| `name` | VARCHAR(100) | e.g. `Monthly mowing contract` |
| `frequency` | ENUM(`WEEKLY`,`MONTHLY`,`QUARTERLY`,`YEARLY`) | |
| `startDate` | DATE | |
| `dayOfMonth` | TINYINT | From `startDate` (1–31) |
| `nextRunDate` | DATE | |
| `endDate` | DATE | Nullable |
| `maxOccurrences` | SMALLINT | Nullable |
| `occurrencesCreated` | SMALLINT | Default 0 |
| `mode` | ENUM(`DRAFT`,`AUTO_SEND`) | |
| `notes` | VARCHAR(1000) | Copied to each invoice |
| `isActive`, `isPaused` | BOOLEAN | |

### `recurring_schedule_lines`
Same columns as `invoice_lines` with `scheduleId` instead of `invoiceId`.

### `recurring_runs`
| Field | Type | Rules |
|---|---|---|
| `id` | INTEGER PK | |
| `scheduleId` | INTEGER FK | → `recurring_schedules.id` |
| `runDate` | DATE | Unique with `scheduleId` |
| `invoiceId` | INTEGER FK | Nullable |
| `result` | ENUM(`CREATED`,`SENT`,`DRAFT_INSTEAD`,`FAILED`) | |
| `message` | VARCHAR(500) | |

**Associations:** `Customer hasMany RecurringSchedule`, `RecurringSchedule hasMany RecurringRun`, `Invoice hasOne RecurringRun`.

---

## Acceptance Criteria (Gherkin)

### US-12.1 — Set up a schedule
#### Scenario: Monthly contract
*   **Given** I am signed in as `BILLING`
*   **When** I create schedule `Monthly mowing` for Oak Ridge: `MOW-S` × 4 at `$45.00`, `MONTHLY`, start `2027-01-01`, mode `AUTO_SEND`
*   **Then** the API returns `201` with next run date `2027-01-01`

#### Scenario: Start date in the past
*   **Given** today is `2026-12-10`
*   **When** I create a schedule starting `2026-12-01`
*   **Then** the API returns `400` with `{ "message": "Start date must be today or later." }`

### US-12.2 — Automatic creation
#### Scenario: Auto-send run
*   **Given** schedule `Monthly mowing` has next run `2027-01-01` and mode `AUTO_SEND`
*   **When** the daily job runs on `2027-01-01` at 06:00
*   **Then** a `SENT` invoice for `$180.00` dated `2027-01-01` is created and emailed to Oak Ridge
*   **And** the next run date is `2027-02-01`

#### Scenario: Draft mode
*   **Given** schedule `Quarterly fertilizing` has mode `DRAFT`
*   **When** the job runs on its date
*   **Then** a `DRAFT` invoice is created and the dashboard shows **"1 recurring draft to review"**

#### Scenario: Month-end start date
*   **Given** a `MONTHLY` schedule starting `2027-01-31`
*   **When** the job runs through April
*   **Then** invoices are dated `2027-01-31`, `2027-02-28`, `2027-03-31`, `2027-04-30`

#### Scenario: Missed runs are caught up
*   **Given** a `WEEKLY` schedule due `2027-03-01` and the server was down until `2027-03-09`
*   **When** the job runs on `2027-03-09`
*   **Then** invoices dated `2027-03-01` and `2027-03-08` are created and the next run is `2027-03-15`

#### Scenario: Customer deactivated
*   **Given** Oak Ridge was deactivated and its schedule is `AUTO_SEND`
*   **When** the job runs
*   **Then** a `DRAFT` is created instead, nothing is emailed, and the run result is `DRAFT_INSTEAD`

### US-12.3 — Pause, edit, or end a schedule
#### Scenario: Pause and resume skips paused dates
*   **Given** a `MONTHLY` schedule on the 1st is paused on `2027-02-15`
*   **When** I resume it on `2027-04-10`
*   **Then** no invoices are created for March 1 or April 1 and the next run is `2027-05-01`

#### Scenario: Ends after max occurrences
*   **Given** a schedule with max occurrences `3` has created 3 invoices
*   **When** the job runs on the next date
*   **Then** no invoice is created and the schedule shows **Ended**

### US-12.4 — See what was created
#### Scenario: Run history
*   **When** I open schedule `Monthly mowing`
*   **Then** I see each run date, its result, and a link to the invoice

---

## Data Ownership & Isolation

| Rule | Requirement |
|---|---|
| **Write scope** | `ADMIN`, `BILLING`. |
| **System user** | Invoices created by the job show **Created by Recurring schedule "<name>"** in history (`userId` null). |
| **Idempotency** | `(scheduleId, runDate)` is unique so a date is billed at most once. |

## API Requirements

| Method | Endpoint | Auth | Roles | Purpose |
|---|---|---|---|---|
| `GET` | `/invoicing/recurring?customerId=&active=` | Yes | All | List schedules |
| `GET` | `/invoicing/recurring/:id` | Yes | All | Schedule with lines and runs |
| `POST` | `/invoicing/recurring` | Yes | ADMIN, BILLING | Create |
| `PUT` | `/invoicing/recurring/:id` | Yes | ADMIN, BILLING | Edit future invoices |
| `POST` | `/invoicing/recurring/:id/pause` | Yes | ADMIN, BILLING | Pause |
| `POST` | `/invoicing/recurring/:id/resume` | Yes | ADMIN, BILLING | Resume |
| `POST` | `/invoicing/recurring/:id/end` | Yes | ADMIN, BILLING | End |

## Screen Requirements

### [View: Recurring Invoices] — route `recurring`
*   Table: Name, Customer, Frequency, Amount, Next Run, Mode, Status (Active / Paused / Ended). **+ New Schedule**.

### [View: Schedule Editor] — route `recurring-edit/:id`
*   Customer, name, frequency, start date, end (never / on date / after N), mode (radio: *Create draft* / *Send automatically*), lines (same editor as invoices), notes.
*   **Runs** tab listing date, result, and invoice link. Buttons **Pause / Resume**, **End Schedule**.

---

## Definition of Done

*   [ ] FR-001 – FR-011 implemented; SC-001 – SC-003 met
*   [ ] Date math in one tested helper (`nextRunDate`) covering month-end and leap years
*   [ ] Every Gherkin scenario has an automated test; `npm test` passes
*   [ ] Merged to `dev` through a pull request

## Out of Scope

*   Usage-based or metered billing
*   Prorating a partial first period
*   Automatic card charges
