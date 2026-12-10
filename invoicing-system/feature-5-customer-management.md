# Feature: Customer Management

**Feature ID:** 5
**Branch pattern:** `feature/5-customer-management`
**Status:** Draft
**Created:** 2026-12-10
**Author:** Amith Deepak
**Input:** Billing staff add and update the customers they bill: contact, billing address, email for invoices, payment terms, tax rate or tax-exempt status, and deactivate customers they no longer serve.
**Depends on:** [Feature 1](feature-1-user-auth-access-control.md), [Feature 4](feature-4-tax-rate-management.md)
**Related:** [Feature 7](feature-7-draft-invoices.md), [Feature 14](feature-14-customer-statements.md)

---

## User Stories

### US-5.1: Add customers
**As a** billing clerk **I want to** add a customer with contact and billing details **so that** I can invoice them.
**Priority:** P1

### US-5.2: Find and update customers
**As a** billing clerk **I want to** search customers and update their details **so that** invoices go to the right place.
**Priority:** P1

### US-5.3: Terms and tax
**As a** billing clerk **I want to** set a customer's payment terms, tax rate, or tax-exempt number **so that** their invoices are calculated correctly.
**Priority:** P1

### US-5.4: Deactivate customers
**As a** billing clerk **I want to** deactivate a customer we no longer serve **so that** they don't clutter new invoices, while their history stays.
**Priority:** P2

### US-5.5: Customer account view
**As a** billing clerk **I want to** see a customer's invoices, payments, and balance in one place **so that** I can answer their questions quickly.
**Priority:** P2

---

## Functional Requirements

- **FR-001**: A customer MUST have `customerNumber` (unique, auto-assigned `C-00001` if blank), `name`, and `email` (valid) for invoice delivery; `contactName`, `phone`, and a second `ccEmail` are optional.
- **FR-002**: Billing address (`address1`, `city`, `state`, `zip`) is required; `address2` is optional.
- **FR-003**: `termsDays` defaults to the company default (Feature 3) and is 0–120.
- **FR-004**: A customer MUST have either a `taxRateId` (default: the default rate) or `taxExempt = true` with a `taxExemptNumber`.
- **FR-005**: Customers MUST NOT be deleted once they have any invoice; they MAY be deactivated. A customer with no invoices MAY be deleted.
- **FR-006**: A customer with an open balance MAY be deactivated, but the UI MUST warn **"This customer still owes $X."**
- **FR-007**: Inactive customers MUST NOT appear in the customer picker for new invoices.
- **FR-008**: Search MUST match number, name, contact name, or email (contains, case-insensitive) and page 25 per page.
- **FR-009**: The customer account view MUST show open balance, overdue balance, unapplied credit, and the last 12 months of invoices, payments, and credit memos.
- **FR-010**: `ADMIN` and `BILLING` write; `VIEWER` reads.

## Assumptions

- Each customer has one billing address; shipping addresses are not needed for this business.
- Balances are calculated from invoices, payments, and credits, not stored on the customer.

## Edge Cases

- Duplicate customer number → `409` `"Customer number already exists."`
- Two customers with the same name → allowed; the picker shows number and city to tell them apart.
- Tax-exempt without a number → `400` `"Tax-exempt number is required."`
- Changing terms or tax rate → applies to new invoices only; drafts already open keep their values until edited.

## Success Criteria

- **SC-001**: A clerk can add a customer in under 2 minutes.
- **SC-002**: Search returns results in under 1 second with 5,000 customers.
- **SC-003**: The account view balance equals the sum of open invoice balances minus unapplied credits in 100% of tests.
- **SC-004**: Every Gherkin scenario has at least one automated test.

---

## Key Entities

- **Customer**: a person or business the company bills.

## Initial Data Model

### `customers`
| Field | Type | Rules |
|---|---|---|
| `id` | INTEGER PK | |
| `customerNumber` | VARCHAR(10) | Required, unique |
| `name` | VARCHAR(100) | Required |
| `contactName` | VARCHAR(100) | Optional |
| `email` | VARCHAR(100) | Required, valid |
| `ccEmail` | VARCHAR(100) | Optional, valid |
| `phone` | VARCHAR(20) | Optional |
| `address1`, `address2`, `city`, `state`, `zip` | VARCHAR | `address2` optional |
| `termsDays` | SMALLINT | 0–120 |
| `taxRateId` | INTEGER FK | → `tax_rates.id`, nullable when exempt |
| `taxExempt` | BOOLEAN | Default `false` |
| `taxExemptNumber` | VARCHAR(30) | Required when exempt |
| `notes` | VARCHAR(1000) | Internal only |
| `isActive` | BOOLEAN | Default `true` |

**Associations:** `Customer hasMany Invoice`, `Customer hasMany Payment`, `Customer hasMany CreditMemo`, `Customer belongsTo TaxRate`.

---

## Acceptance Criteria (Gherkin)

### US-5.1 — Add customers
#### Scenario: Clerk adds a customer
*   **Given** I am signed in as `BILLING`
*   **When** I add `Oak Ridge HOA`, email `board@oakridge.test`, address `2 Oak Rd, Edmond, OK 73034`
*   **Then** the API returns `201` with customer number `C-00001`, terms `30`, and the default tax rate

#### Scenario: Missing email
*   **When** I add a customer without an email
*   **Then** the API returns `400` with `{ "message": "Email is required." }`

#### Scenario: Duplicate number
*   **Given** customer `C-00001` exists
*   **When** I add a customer with number `C-00001`
*   **Then** the API returns `409` with `{ "message": "Customer number already exists." }`

### US-5.2 — Find and update customers
#### Scenario: Search by email
*   **Given** customer `Oak Ridge HOA` has email `board@oakridge.test`
*   **When** I search `oakridge`
*   **Then** `Oak Ridge HOA` is in the results

#### Scenario: Update the email
*   **When** I change Oak Ridge's email to `treasurer@oakridge.test`
*   **Then** the next invoice email is sent to `treasurer@oakridge.test`

### US-5.3 — Terms and tax
#### Scenario: Tax-exempt customer
*   **Given** customer `First Church` is tax-exempt with number `EX-55120`
*   **When** I create an invoice for `First Church`
*   **Then** the invoice tax is `$0.00` and the PDF shows **Tax exempt: EX-55120**

#### Scenario: Exempt without a number
*   **When** I mark a customer tax-exempt with no exempt number
*   **Then** the API returns `400` with `{ "message": "Tax-exempt number is required." }`

### US-5.4 — Deactivate customers
#### Scenario: Customer with invoices cannot be deleted
*   **Given** `Oak Ridge HOA` has invoice `INV-001042`
*   **When** I `DELETE /invoicing/customers/1`
*   **Then** the API returns `409` with `{ "message": "Customer has invoices. Deactivate instead." }`

#### Scenario: Deactivated customer hidden from new invoices
*   **When** I deactivate `Oak Ridge HOA`
*   **Then** it does not appear in the New Invoice customer picker

### US-5.5 — Customer account view
#### Scenario: Account balance
*   **Given** Oak Ridge has open invoices of `$500.00` and `$250.00` and `$100.00` unapplied credit
*   **When** I open the customer account
*   **Then** I see **Open balance $750.00** and **Available credit $100.00**

---

## Data Ownership & Isolation

| Rule | Requirement |
|---|---|
| **Read scope** | All roles. |
| **Write scope** | `ADMIN`, `BILLING`. `VIEWER` gets `403`. |
| **Internal notes** | `notes` never print on invoices or statements. |

## API Requirements

| Method | Endpoint | Auth | Roles | Purpose |
|---|---|---|---|---|
| `GET` | `/invoicing/customers?search=&active=&page=` | Yes | All | List / search |
| `GET` | `/invoicing/customers/:id` | Yes | All | Details |
| `GET` | `/invoicing/customers/:id/account` | Yes | All | Balances and history |
| `POST` | `/invoicing/customers` | Yes | ADMIN, BILLING | Add |
| `PUT` | `/invoicing/customers/:id` | Yes | ADMIN, BILLING | Update / deactivate |
| `DELETE` | `/invoicing/customers/:id` | Yes | ADMIN, BILLING | Delete (no invoices only) |

**Account response** (`200`):
```json
{ "customerId": 1, "openBalance": "750.00", "overdueBalance": "250.00", "availableCredit": "100.00",
  "invoices": [ { "invoiceNumber": "INV-001042", "total": "500.00", "balanceDue": "500.00", "status": "SENT", "dueDate": "2026-12-31" } ] }
```

## Screen Requirements

### [View: Customers] — route `customers`
*   Search box, Active/Inactive filter, table: Number, Name, Contact, Email, City, Open Balance. **+ Add Customer**.
*   Empty state **"No customers yet. Add your first customer."**

### [View: Customer Account] — route `customer/:id`
*   Header with name, contact, email, phone, terms, tax; balance cards (Open, Overdue, Credit).
*   Tabs: **Invoices**, **Payments**, **Credit Memos**, **Details** (edit form). Buttons **New Invoice**, **Record Payment**, **Statement**.

---

## Definition of Done

*   [ ] FR-001 – FR-010 implemented; SC-001 – SC-004 met
*   [ ] Every Gherkin scenario has an automated test; `npm test` passes
*   [ ] Merged to `dev` through a pull request

## Out of Scope

*   Importing customers from a spreadsheet
*   Credit limits and credit holds
*   Multiple contacts or addresses per customer
