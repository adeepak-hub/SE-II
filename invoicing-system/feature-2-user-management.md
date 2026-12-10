# Feature: User Management

**Feature ID:** 2
**Branch pattern:** `feature/2-user-management`
**Status:** Draft
**Created:** 2026-12-10
**Author:** Amith Deepak
**Input:** The owner adds staff accounts, sets each person's role, resets a forgotten password, and deactivates people who leave. Everyone can update their own name and password.
**Depends on:** [Feature 1](feature-1-user-auth-access-control.md)
**Related:** Activity history on invoices shows which user did what ([Feature 8](feature-8-invoice-lifecycle.md))

---

## User Stories

### US-2.1: Add users
**As an** admin **I want to** add a staff member with a role and a temporary password **so that** they can sign in.
**Priority:** P1

### US-2.2: Change roles
**As an** admin **I want to** change a user's role **so that** their access matches their job.
**Priority:** P2

### US-2.3: Deactivate users
**As an** admin **I want to** deactivate a user who has left **so that** they can no longer sign in, while their past work stays on record.
**Priority:** P1

### US-2.4: Reset a password
**As an** admin **I want to** set a new temporary password for a user **so that** they can get back in.
**Priority:** P2

### US-2.5: Update my profile
**As a** staff member **I want to** change my name and password **so that** my account stays current and secure.
**Priority:** P2

---

## Functional Requirements

- **FR-001**: Only `ADMIN` may list, add, edit, deactivate, or reset passwords for other users.
- **FR-002**: A new user MUST have `fName`, `lName`, `email` (valid, unique), `role`, and a temporary password of at least 8 characters with a letter and a number.
- **FR-003**: A user created or reset by an admin MUST change their password at next sign-in (`mustChangePassword = true`).
- **FR-004**: Users MUST NOT be deleted; deactivating sets `isActive = false` and deletes their sessions.
- **FR-005**: The system MUST always keep at least one active `ADMIN`; deactivating or demoting the last one returns `409`.
- **FR-006**: Any user MAY update their own `fName`, `lName`, and password; changing their own password requires the current password.
- **FR-007**: Changing a user's role takes effect on their next request.

## Assumptions

- A small business has fewer than 25 users, so the list does not need paging.
- Email is the sign-in name and can be changed by an admin.

## Edge Cases

- Email already used by another user → `409` `"Email is already in use."`
- Admin deactivates themself while another admin exists → allowed; they are signed out.
- Wrong current password on self-change → `400` `"Current password is incorrect."`
- New password same as the old one → `400` `"Choose a different password."`

## Success Criteria

- **SC-001**: An admin can add a user in under 1 minute.
- **SC-002**: A deactivated user is blocked on their very next request in 100% of tests.
- **SC-003**: Every Gherkin scenario has at least one automated test.

---

## Key Entities

- **User** (from Feature 1), plus `mustChangePassword`.

## Initial Data Model

### `users` (added fields)
| Field | Type | Rules |
|---|---|---|
| `mustChangePassword` | BOOLEAN | Default `true` for new and reset accounts |
| `createdBy` | INTEGER FK | → `users.id`, nullable for the first admin |
| `lastLoginAt` | DATETIME | Set on sign-in |

---

## Acceptance Criteria (Gherkin)

### US-2.1 — Add users
#### Scenario: Admin adds a billing clerk
*   **Given** I am signed in as `ADMIN`
*   **When** I add `Sam Diaz`, `sam@acme.test`, role `BILLING`, temporary password `Start123`
*   **Then** the API returns `201` and Sam appears in the user list as **Active**
*   **And** Sam must change the password at first sign-in

#### Scenario: Duplicate email
*   **Given** `pat@acme.test` exists
*   **When** I add another user with `pat@acme.test`
*   **Then** the API returns `409` with `{ "message": "Email is already in use." }`

#### Scenario: Weak temporary password
*   **When** I add a user with password `abc`
*   **Then** I see **"Password must be at least 8 characters with a letter and a number."**

#### Scenario: Billing user cannot add users
*   **Given** I am signed in as `BILLING`
*   **When** I `POST /invoicing/users`
*   **Then** the API returns `403`

### US-2.2 — Change roles
#### Scenario: Admin changes a role
*   **Given** Sam is `BILLING`
*   **When** I change Sam to `VIEWER`
*   **Then** Sam's next `POST /invoicing/invoices` returns `403`

#### Scenario: Last admin cannot be demoted
*   **Given** I am the only active `ADMIN`
*   **When** I change my role to `BILLING`
*   **Then** the API returns `409` with `{ "message": "At least one active admin is required." }`

### US-2.3 — Deactivate users
#### Scenario: Deactivated user is signed out
*   **Given** Sam is signed in
*   **When** I deactivate Sam
*   **Then** Sam's next request returns `401`
*   **And** invoices Sam created still show **Created by Sam Diaz**

### US-2.4 — Reset a password
#### Scenario: Admin resets a password
*   **When** I reset Pat's password to `Reset2026`
*   **Then** Pat can sign in with `Reset2026` and is asked to choose a new password

### US-2.5 — Update my profile
#### Scenario: Change my password
*   **Given** my current password is `Winter2026!`
*   **When** I enter current `Winter2026!` and new `Spring2027!`
*   **Then** the API returns `200` and I can sign in with `Spring2027!`

#### Scenario: Wrong current password
*   **When** I enter current password `nope`
*   **Then** the API returns `400` with `{ "message": "Current password is incorrect." }`

---

## Data Ownership & Isolation

| Rule | Requirement |
|---|---|
| **Read scope** | `ADMIN` reads all users; other roles read only `/invoicing/me`. |
| **Write scope** | `ADMIN` writes any user; everyone writes their own name and password. |
| **History** | Deactivated users stay linked to the invoices, payments, and notes they created. |

## API Requirements

| Method | Endpoint | Auth | Roles | Purpose |
|---|---|---|---|---|
| `GET` | `/invoicing/users` | Yes | ADMIN | List users |
| `POST` | `/invoicing/users` | Yes | ADMIN | Add user |
| `PUT` | `/invoicing/users/:id` | Yes | ADMIN | Edit name, email, role, active |
| `POST` | `/invoicing/users/:id/reset-password` | Yes | ADMIN | Set temporary password |
| `PUT` | `/invoicing/me` | Yes | All | Update own name |
| `PUT` | `/invoicing/me/password` | Yes | All | Change own password |

**Add user request** (`201`):
```json
{ "fName": "Sam", "lName": "Diaz", "email": "sam@acme.test", "role": "BILLING", "password": "Start123" }
```

## Screen Requirements

### [View: Users] — route `users` (ADMIN only)
*   Table: Name, Email, Role, Active, Last Sign-In. **+ Add User** button.
*   Row actions: **Edit**, **Reset Password**, **Deactivate / Activate**.

### [Dialog: Add / Edit User]
*   Fields: first name, last name, email, role (select), temporary password (add only). **Save**, **Cancel**.

### [View: My Profile] — route `profile`
*   Name fields with **Save**; Change Password section with current, new, and confirm fields.

---

## Definition of Done

*   [ ] FR-001 – FR-007 implemented; SC-001 – SC-003 met
*   [ ] Every Gherkin scenario has an automated test; `npm test` passes
*   [ ] Merged to `dev` through a pull request

## Out of Scope

*   Custom roles or per-permission settings
*   Inviting users by email
