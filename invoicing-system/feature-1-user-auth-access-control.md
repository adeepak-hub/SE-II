# Feature: User Authentication & Access Control

**Feature ID:** 1
**Branch pattern:** `feature/1-user-auth-access-control`
**Status:** Draft
**Created:** 2026-12-10
**Author:** Amith Deepak
**Input:** Staff sign in with email and password, stay signed in for a work day, sign out, and only see the menus and actions their role allows (`ADMIN`, `BILLING`, `VIEWER`).
**Depends on:** None
**Related:** [Feature 2 – User Management](feature-2-user-management.md)

---

## User Stories

### US-1.1: Sign in
**As a** staff member **I want to** sign in with my email and password **so that** I can work with invoices and customers.
**Priority:** P1

### US-1.2: Stay signed in, then expire
**As a** staff member **I want to** stay signed in for my work day **so that** I don't have to sign in after every action, while an idle session still expires.
**Priority:** P1

### US-1.3: Sign out
**As a** staff member **I want to** sign out **so that** nobody else can use my session on a shared computer.
**Priority:** P1

### US-1.4: Role-based access
**As the** owner **I want** each user to have a role **so that** only the right people can change settings, invoices, and payments.
**Priority:** P1

---

## Functional Requirements

- **FR-001**: Users MUST sign in with `email` (case-insensitive) and `password`. Passwords MUST be stored as bcrypt hashes (cost 10 or more).
- **FR-002**: A successful sign-in MUST create a session row and return a signed token (JWT) that expires after **12 hours**.
- **FR-003**: Every API request except `POST /invoicing/login` MUST carry `Authorization: Bearer <token>`; a missing, expired, or signed-out token returns `401` `"Please sign in again."`.
- **FR-004**: Wrong email or password MUST return the same `401` `"Invalid email or password."` so the response does not reveal which part was wrong.
- **FR-005**: After **5** failed sign-ins in 15 minutes, the account MUST be locked for 15 minutes (`423` `"Account locked. Try again in 15 minutes."`).
- **FR-006**: Inactive users (Feature 2) MUST NOT be able to sign in (`403` `"Your account is inactive."`).
- **FR-007**: Sign-out MUST delete the session so the token stops working immediately.
- **FR-008**: Each endpoint MUST declare the roles allowed; a signed-in user with another role gets `403` `"You do not have permission to do that."`.
- **FR-009**: The UI MUST hide menu items and buttons the user's role cannot use.

## Assumptions

- Each person has their own account; shared logins are not allowed.
- Password reset is done by an `ADMIN` in Feature 2 (no self-service email reset in this version).

## Edge Cases

- Email typed with capitals or spaces → trimmed and lower-cased before lookup.
- Token from a user who was deactivated after signing in → next request returns `401` and the session is deleted.
- Two browsers signed in as the same user → both sessions are valid until each expires or signs out.
- Locked account tries the correct password → still `423` until the lock ends.

## Success Criteria

- **SC-001**: 100% of endpoints are covered by an authorization test for each role.
- **SC-002**: Sign-in completes in under 1 second for a valid user.
- **SC-003**: No password or hash appears in any API response or log.

---

## Key Entities

- **User**: a staff member with an email, password hash, role, and active flag.
- **Session**: one signed-in browser for one user, with an expiry time.

## Initial Data Model

### `users`
| Field | Type | Rules |
|---|---|---|
| `id` | INTEGER PK | |
| `fName`, `lName` | VARCHAR(50) | Required |
| `email` | VARCHAR(100) | Required, unique, stored lower-case |
| `passwordHash` | VARCHAR(255) | bcrypt |
| `role` | ENUM(`ADMIN`,`BILLING`,`VIEWER`) | Required |
| `isActive` | BOOLEAN | Default `true` |
| `failedLogins` | TINYINT | Default 0 |
| `lockedUntil` | DATETIME | Nullable |

### `sessions`
| Field | Type | Rules |
|---|---|---|
| `id` | INTEGER PK | |
| `userId` | INTEGER FK | → `users.id`, cascade delete |
| `token` | VARCHAR(512) | Unique |
| `expiresAt` | DATETIME | Sign-in time + 12 h |

**Associations:** `User hasMany Session`.

---

## Acceptance Criteria (Gherkin)

### US-1.1 — Sign in
#### Scenario: Valid sign-in
*   **Given** an active `BILLING` user `pat@acme.test` with password `Winter2026!`
*   **When** I sign in with `PAT@acme.test` and `Winter2026!`
*   **Then** the API returns `200` with a token and my name and role
*   **And** I land on the Dashboard

#### Scenario: Wrong password
*   **Given** user `pat@acme.test` exists
*   **When** I sign in with password `wrong`
*   **Then** the API returns `401` with `{ "message": "Invalid email or password." }`

#### Scenario: Unknown email
*   **When** I sign in as `nobody@acme.test`
*   **Then** the API returns `401` with `{ "message": "Invalid email or password." }`

#### Scenario: Account locks after five failures
*   **Given** I entered the wrong password 5 times in 10 minutes
*   **When** I sign in with the correct password
*   **Then** the API returns `423` with `{ "message": "Account locked. Try again in 15 minutes." }`

#### Scenario: Inactive user
*   **Given** user `old@acme.test` is inactive
*   **When** they sign in with the correct password
*   **Then** the API returns `403` with `{ "message": "Your account is inactive." }`

### US-1.2 — Stay signed in, then expire
#### Scenario: Expired token
*   **Given** my token was issued 13 hours ago
*   **When** I open the invoice list
*   **Then** the API returns `401` and I am sent to the Sign In page with **"Please sign in again."**

### US-1.3 — Sign out
#### Scenario: Token stops working after sign-out
*   **Given** I am signed in
*   **When** I click **Sign Out** and the old token is reused
*   **Then** the API returns `401`

### US-1.4 — Role-based access
#### Scenario: Viewer cannot create an invoice
*   **Given** I am signed in as a `VIEWER`
*   **When** I `POST /invoicing/invoices`
*   **Then** the API returns `403` with `{ "message": "You do not have permission to do that." }`
*   **And** the **+ New Invoice** button is not shown to me

#### Scenario: Billing user cannot change company settings
*   **Given** I am signed in as `BILLING`
*   **When** I `PUT /invoicing/settings`
*   **Then** the API returns `403`

---

## Data Ownership & Isolation

| Rule | Requirement |
|---|---|
| **Own session** | A user can only sign out their own session. |
| **Role scope** | Every route lists its roles; default is deny. |
| **Secrets** | `passwordHash`, `failedLogins`, `lockedUntil` are never returned by the API. |

## API Requirements

| Method | Endpoint | Auth | Roles | Purpose |
|---|---|---|---|---|
| `POST` | `/invoicing/login` | No | — | Sign in |
| `POST` | `/invoicing/logout` | Yes | All | Sign out |
| `GET` | `/invoicing/me` | Yes | All | Current user and role |

**Sign-in request / response** (`200`):
```json
{ "email": "pat@acme.test", "password": "Winter2026!" }
```
```json
{ "token": "eyJhbGciOi...", "user": { "id": 3, "fName": "Pat", "lName": "Lee", "email": "pat@acme.test", "role": "BILLING" } }
```

## Screen Requirements

### [View: Sign In] — route `login`
*   Email and password fields, **Sign In** button, error alert under the form.
*   Pressing Enter in the password field submits.

### [Component: App Bar]
*   Company name on the left; user's name and role, and **Sign Out**, in a menu on the right.
*   Navigation shows only the items allowed for the role (for example, `VIEWER` sees Invoices, Customers, Reports; no Settings or Users).

---

## Definition of Done

*   [ ] FR-001 – FR-009 implemented; SC-001 – SC-003 met
*   [ ] Every Gherkin scenario has an automated test; `npm test` passes
*   [ ] Role check is one shared middleware used by every route
*   [ ] Merged to `dev` through a pull request

## Out of Scope

*   Self-service password reset by email
*   Single sign-on (Google/Microsoft) and two-factor authentication
*   Customer portal logins (customers do not sign in)
