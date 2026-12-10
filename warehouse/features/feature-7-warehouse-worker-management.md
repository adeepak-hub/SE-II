# Feature: Warehouse Worker Management

**Feature ID:** 7
**Branch pattern:** `feature/7-warehouse-worker-management`
**Status:** Ready
**Created:** 2026-12-09
**Author:** Amith Deepak
**Input:** The manager adds, updates, and deactivates employee user accounts — name, email, role, home warehouse, default menu — and resets passwords.
**Depends on:** [Feature 1](feature-1-user-auth-access-control.md), [Feature 3](feature-3-warehouse-management.md)
**Related:** [ADR-0002 Security](../docs/adr/0002-security-and-role-based-access.md) · Screens: [employee-list.png](../docs/ui/feature-7/employee-list.png), [employee-edit.png](../docs/ui/feature-7/employee-edit.png)

---

## User Stories

### US-7.1: Add warehouse staff users
**As the** manager **I want to** add an employee with a role, home warehouse, and temporary password **so that** they can sign in and do their job.
**Priority:** P1

### US-7.2: Update warehouse staff
**As the** manager **I want to** change an employee's name, email, role, warehouse, or default menu, and reset their password **so that** access matches their current job.
**Priority:** P1

### US-7.3: Deactivate warehouse staff
**As the** manager **I want to** deactivate an employee who left **so that** they can no longer sign in, while their history (orders picked, counts) stays.
**Priority:** P1

---

## Functional Requirements

- **FR-001**: Only `MANAGER` may list, add, update, deactivate, or reset passwords for employees.
- **FR-002**: An employee MUST have `firstName`, `lastName`, unique `email`, `role`, `warehouseId`, and `defaultMenu`.
- **FR-003**: `defaultMenu` MUST be a menu the role is allowed to open (e.g. a `DRIVER` cannot default to `OFFICE`); if not given, it defaults by role (`MANAGER`/`INVENTORY_CLERK` → `OFFICE`, `WAREHOUSE_WORKER`/`SHIPPING_CLERK` → `FLOOR`, `DRIVER` → `TRUCK`).
- **FR-004**: Temporary passwords MUST be at least 10 characters with a letter and a number; the employee MUST change it at first sign in (`mustChangePassword = true`).
- **FR-005**: Employees MUST NOT be deleted; deactivating sets `isActive = false` and deletes their sessions (Feature 1 FR-008).
- **FR-006**: A manager MUST NOT deactivate themself or remove the last active `MANAGER` role.
- **FR-007**: An employee assigned as the driver on an active route MUST be unassigned (Feature 8) before deactivation.
- **FR-008**: The API MUST never return `passwordHash`.

## Assumptions

- Feature 1 provides sign in, sign out, and the first-sign-in change-password page.
- Employee hours, pay, and HR records are handled outside this system.

## Edge Cases

- Duplicate email (any case) → `409` `"Email is already in use."`
- Role changed to `DRIVER` while default menu is `OFFICE` → `400` `"Default menu is not allowed for this role."`
- Deactivating the only manager → `409` `"At least one active manager is required."`
- Reactivating an employee → allowed; they must reset their password.

## Success Criteria

- **SC-001**: A deactivated employee's existing token stops working on the next request (tested).
- **SC-002**: A manager can onboard a new worker in under 2 minutes.
- **SC-003**: Every Gherkin scenario has at least one automated test.

---

## Key Entities

- **Employee (User)**: defined in Feature 1; this feature adds manager maintenance and `mustChangePassword`.
- **Warehouse**: the building the employee works in (Feature 3).

## Initial Data Model

Adds to `users` (Feature 1):

| Field | Type | Rules |
|---|---|---|
| `phone` | VARCHAR(20) | Optional |
| `mustChangePassword` | BOOLEAN | `true` for new or reset accounts |
| `createdBy` | INTEGER FK | → `users.id` |

**Associations:** `Warehouse hasMany User`; `Route belongsTo User (driver)` (Feature 8).

---

## Acceptance Criteria (Gherkin)

### US-7.1 — Add warehouse staff users
#### Scenario: Manager adds a warehouse worker
*   **Given** I am signed in as a `MANAGER`
*   **When** I add `Jack Smith`, `jack@davidswholesale.com`, role `WAREHOUSE_WORKER`, warehouse `OKC1`, temporary password `Welcome2026`
*   **Then** the API returns `201` without a password field
*   **And** Jack's default menu is `FLOOR` and he must change his password at first sign in

#### Scenario: Duplicate email
*   **Given** `jack@davidswholesale.com` exists
*   **When** I add another employee with `JACK@davidswholesale.com`
*   **Then** the API returns `409` with `{ "message": "Email is already in use." }`

#### Scenario: Weak temporary password
*   **When** I add an employee with password `abc`
*   **Then** I see **"Password must be at least 10 characters with a letter and a number."**

#### Scenario: Non-manager cannot add employees
*   **Given** I am signed in as an `INVENTORY_CLERK`
*   **When** I send `POST /warehouse/employees`
*   **Then** the API returns `403`

### US-7.2 — Update warehouse staff
#### Scenario: Manager changes a role
*   **Given** Jack is a `WAREHOUSE_WORKER`
*   **When** I change his role to `SHIPPING_CLERK` and save
*   **Then** his next request uses `SHIPPING_CLERK` permissions

#### Scenario: Default menu not allowed for role
*   **When** I set role `DRIVER` and default menu `OFFICE`
*   **Then** the API returns `400` with `{ "message": "Default menu is not allowed for this role." }`

#### Scenario: Manager resets a password
*   **When** I click **Reset Password** for Jack and enter `Temp2026pass`
*   **Then** Jack's sessions are deleted and he must change his password at next sign in

### US-7.3 — Deactivate warehouse staff
#### Scenario: Manager deactivates an employee
*   **Given** Jack is signed in on a handheld
*   **When** I deactivate Jack
*   **Then** Jack's next request returns `401`
*   **And** Jack still appears as picker on his past orders

#### Scenario: Last manager cannot be deactivated
*   **Given** I am the only active `MANAGER`
*   **When** I deactivate myself
*   **Then** the API returns `409` with `{ "message": "At least one active manager is required." }`

---

## Data Ownership & Isolation

| Rule | Requirement |
|---|---|
| **Read / write scope** | `MANAGER` only; all other roles `403` on `/warehouse/employees*`. |
| **Self scope** | Every user may change only their own password via `PUT /warehouse/me/password`. |
| **Secrets** | `passwordHash` excluded from every response by a default model scope. |

## API Requirements

| Method | Endpoint | Auth | Roles | Purpose |
|---|---|---|---|---|
| `GET` | `/warehouse/employees?warehouseId=&role=&active=` | Yes | MANAGER | List |
| `POST` | `/warehouse/employees` | Yes | MANAGER | Add |
| `PUT` | `/warehouse/employees/:id` | Yes | MANAGER | Update / deactivate |
| `POST` | `/warehouse/employees/:id/reset-password` | Yes | MANAGER | Reset password |
| `PUT` | `/warehouse/me/password` | Yes | All | Change own password |

**Add request:**
```json
{ "firstName": "Jack", "lastName": "Smith", "email": "jack@davidswholesale.com",
  "role": "WAREHOUSE_WORKER", "warehouseId": 1, "defaultMenu": "FLOOR", "password": "Welcome2026" }
```

## Screen Requirements

### [View: Employees] — route `employees` · ![Employee list](../docs/ui/feature-7/employee-list.png)
*   Path **Office → Company → Employees** (managers only). Table: Name, Email, Role, Warehouse, Default Menu, Active.
*   Filters by warehouse and role; **+ Add Employee**.

### [View: Employee Edit] — route `employee-edit` · ![Employee edit](../docs/ui/feature-7/employee-edit.png)
*   Fields: First Name, Last Name, Email, Phone, Role, Warehouse, Default Menu (options limited by role), Temporary Password (add only).
*   Buttons **Save**, **Cancel**, **Reset Password**, **Deactivate** (confirm dialog).

---

## Definition of Done

*   [ ] FR-001 – FR-008 implemented; SC-001 – SC-003 met
*   [ ] Every Gherkin scenario has an automated test; `npm test` passes
*   [ ] Reference docs updated; merged to `dev` through a pull request

## Out of Scope

*   Time clock, scheduling, and payroll
*   Productivity reporting by employee
*   Fine-grained permissions beyond the five roles
