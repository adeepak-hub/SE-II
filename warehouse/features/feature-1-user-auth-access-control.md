# Feature: User Authentication & Access Control

**Feature ID:** 1
**Branch pattern:** `feature/1-user-auth-access-control`
**Status:** Ready
**Created:** 2026-12-09
**Author:** Amith Deepak
**Input:** Employees sign in and out, stay signed in, and see only the menus and actions their role allows (Office, Warehouse Floor, Truck).
**Depends on:** None (first feature). Users are seeded until [Feature 7 — Warehouse Worker Management](feature-7-warehouse-worker-management.md) ships.
**Related:** [ADR-0002 Security](../docs/adr/0002-security-and-role-based-access.md) · [NFR](../docs/nfr/quality-attributes.md) · Screens: [login.png](../docs/ui/feature-1/login.png), [home-menu.png](../docs/ui/feature-1/home-menu.png)

---

## User Stories

### US-1.1: Sign in
**As an** employee **I want to** sign in with my email and password **so that** I can use the warehouse system.
**Priority:** P1 · **Independent test:** Valid credentials return a session token and open my default menu.

### US-1.2: Sign out
**As a** signed-in employee **I want to** sign out **so that** nobody else can use my session on a shared device.
**Priority:** P1 · **Independent test:** After sign out, the old token returns `401`.

### US-1.3: Stay signed in
**As an** employee **I want** my session to survive a page refresh until it expires **so that** I do not sign in again during a shift.
**Priority:** P2 · **Independent test:** Refresh keeps me on the same page while the session is valid.

### US-1.4: Block unauthenticated access
**As the** warehouse manager **I want** every page and API call to require a session **so that** company data is never public.
**Priority:** P1 · **Independent test:** Any protected route without a token returns `401` / redirects to Sign in.

### US-1.5: Enforce role permissions
**As the** warehouse manager **I want** each role to see only its menus and actions **so that** workers cannot change data they are not responsible for.
**Priority:** P1 · **Independent test:** A Driver calling an Office-only endpoint receives `403`.

---

## Functional Requirements

- **FR-001**: Users MUST sign in with `email` + `password`; passwords MUST be stored only as bcrypt hashes.
- **FR-002**: A successful sign in MUST create a `sessions` row and return a Bearer token that expires after **12 hours** (one shift).
- **FR-003**: Sign out MUST delete the session row; the token MUST be rejected afterward.
- **FR-004**: Every API route except `POST /warehouse/login` MUST require a valid, unexpired session (`401` otherwise).
- **FR-005**: Each user MUST have exactly one role: `MANAGER`, `INVENTORY_CLERK`, `WAREHOUSE_WORKER`, `SHIPPING_CLERK`, or `DRIVER`.
- **FR-006**: Each route MUST declare the roles allowed to call it; an authenticated user with any other role MUST receive `403`.
- **FR-007**: Each user MUST have a `defaultMenu` (`OFFICE`, `FLOOR`, `TRUCK`) shown after sign in; the Home page MUST only show menus the role may open (see permission matrix).
- **FR-008**: Deactivated users (`isActive = false`) MUST NOT be able to sign in, and their open sessions MUST be deleted when they are deactivated.
- **FR-009**: Five failed sign-in attempts in 15 minutes MUST lock the account for 15 minutes.
- **FR-010**: Error messages for bad credentials MUST NOT reveal whether the email exists.

### Role permission matrix

| Menu / area | MANAGER | INVENTORY_CLERK | WAREHOUSE_WORKER | SHIPPING_CLERK | DRIVER |
|---|---|---|---|---|---|
| Office menu (company, warehouses, items, suppliers, stores, routes, orders, counts, reports) | Yes | Yes (no employee admin) | — | — | — |
| Employee management | Yes | — | — | — | — |
| Warehouse Floor menu (receive, put-away, pick, count) | Yes | — | Yes | Yes (ship, load) | — |
| Truck menu (load, route, deliver) | Yes | — | — | Load only | Yes |

---

## Assumptions

- One company runs one or more warehouses; every employee belongs to one warehouse (`warehouseId`).
- Floor and truck users work on handheld devices, so their screens use the mobile layout.
- Password reset is done by a manager in Feature 7, not by email.

## Edge Cases

- Email entered with different letter case or spaces → trimmed and compared case-insensitively.
- Expired token → `401` with `"Session expired. Please sign in again."` and the SPA clears local session data.
- User deactivated while signed in → next request `401`.
- Role changed while signed in → new permissions apply on the next request (role read from DB, not only from the token).
- Locked account with correct password → still `423` until the lock time passes.

## Success Criteria

- **SC-001**: 100% of protected endpoints return `401` without a token and `403` for a disallowed role in automated tests.
- **SC-002**: A user signs in and reaches their default menu in under 10 seconds.
- **SC-003**: Every Gherkin scenario below has at least one automated test.

---

## Key Entities

- **User (Employee)**: a person who signs in; has a role, default menu, and home warehouse.
- **Session**: a revocable sign-in token tied to one user with an expiration time.
- **Role**: one of five fixed values that decides which menus and endpoints a user can use.

## Initial Data Model

### `users`
| Field | Type | Rules |
|---|---|---|
| `id` | INTEGER PK | Auto-increment |
| `firstName` / `lastName` | VARCHAR(50) | Required |
| `email` | VARCHAR(100) | Required, unique, stored lowercase |
| `passwordHash` | VARCHAR(100) | bcrypt; never returned by the API |
| `role` | ENUM | `MANAGER`, `INVENTORY_CLERK`, `WAREHOUSE_WORKER`, `SHIPPING_CLERK`, `DRIVER` |
| `defaultMenu` | ENUM | `OFFICE`, `FLOOR`, `TRUCK` |
| `warehouseId` | INTEGER FK | → `warehouses.id` |
| `isActive` | BOOLEAN | Default `true` |
| `failedLoginCount` / `lockedUntil` | INTEGER / DATETIME | Lockout tracking |
| `createdAt` / `updatedAt` | DATETIME | Timestamps |

### `sessions`
| Field | Type | Rules |
|---|---|---|
| `id` | INTEGER PK | Auto-increment |
| `token` | VARCHAR(255) | Unique; signed JWT |
| `userId` | INTEGER FK | → `users.id`, cascade delete |
| `expirationDate` | DATETIME | Sign-in time + 12 h |

**Associations:** `User hasMany Session`; `Session belongsTo User`; `User belongsTo Warehouse`.

---

## Acceptance Criteria (Gherkin)

### US-1.1 — Sign in
#### Scenario: Employee signs in with valid credentials
*   **Given** an active user `pat@davidswholesale.com` with role `INVENTORY_CLERK` and default menu `OFFICE`
*   **When** I enter that email and the correct password and click **Sign in**
*   **Then** the API returns `200` with a `token`, `user.role` and `user.defaultMenu`
*   **And** I land on the **Office** menu

#### Scenario: Employee signs in with a wrong password
*   **Given** an active user `pat@davidswholesale.com`
*   **When** I sign in with the wrong password
*   **Then** the API returns `401` with `{ "message": "Invalid email or password." }`
*   **And** no session is created

#### Scenario: Deactivated employee cannot sign in
*   **Given** user `sam@davidswholesale.com` has `isActive = false`
*   **When** I sign in with the correct password
*   **Then** the API returns `401` with `{ "message": "Invalid email or password." }`

#### Scenario: Account locks after five failed attempts
*   **Given** I have failed to sign in 5 times in the last 15 minutes
*   **When** I sign in with the correct password
*   **Then** the API returns `423` with `{ "message": "Account locked. Try again in 15 minutes." }`

#### Scenario: Sign in with empty fields
*   **Given** I am on the Sign in page
*   **When** I click **Sign in** with the email or password empty
*   **Then** I see **"Email is required."** or **"Password is required."** and no request is sent

### US-1.2 — Sign out
#### Scenario: Employee signs out
*   **Given** I am signed in
*   **When** I click **Sign out**
*   **Then** my session row is deleted and I return to the Sign in page
*   **And** a request with the old token returns `401`

### US-1.3 — Stay signed in
#### Scenario: Session survives a page refresh
*   **Given** I signed in less than 12 hours ago
*   **When** I refresh the browser
*   **Then** I stay on the same page without signing in again

#### Scenario: Expired session
*   **Given** my session expired
*   **When** I open any page
*   **Then** I am sent to Sign in with **"Session expired. Please sign in again."**

### US-1.4 — Block unauthenticated access
#### Scenario: API request without a token
*   **Given** I have no token
*   **When** I request `GET /warehouse/items`
*   **Then** the API returns `401` with `{ "message": "Unauthorized." }`

### US-1.5 — Enforce role permissions
#### Scenario: Driver cannot open an Office endpoint
*   **Given** I am signed in as a `DRIVER`
*   **When** I request `POST /warehouse/items`
*   **Then** the API returns `403` with `{ "message": "You do not have permission to do this." }`

#### Scenario: Home shows only allowed menus
*   **Given** I am signed in as a `WAREHOUSE_WORKER`
*   **When** I open Home
*   **Then** I see the **Warehouse Floor** tile and do not see **Office** or **Truck**

---

## Data Ownership & Isolation

| Rule | Requirement |
|---|---|
| **Read scope** | A session can only read its own user via `GET /warehouse/me`. |
| **Write scope** | Users cannot change their own role, warehouse, or active flag. |
| **Role scope** | Each route checks `req.user.role` against its allowed list → `403` if not allowed. |
| **Warehouse scope** | Operational data (orders, inventory, counts) is filtered by `req.user.warehouseId`; another warehouse's record → `404`. Managers may pass `?warehouseId=`. |
| **Token scope** | Tokens are validated against the `sessions` table on every request (revocable). |
| **Implementation** | `authenticate` and `requireRole(...roles)` middleware in `app/authorization/`. |

---

## API Requirements

| Method | Endpoint | Auth | Roles | Purpose |
|---|---|---|---|---|
| `POST` | `/warehouse/login` | No | — | Sign in; returns token + user |
| `POST` | `/warehouse/logout` | Yes | All | Delete current session |
| `GET` | `/warehouse/me` | Yes | All | Current user, role, menus |

**Sign in request:**
```json
{ "email": "pat@davidswholesale.com", "password": "S3cure!pass" }
```
**Sign in response** (`200`):
```json
{
  "token": "eyJhbGciOi...",
  "expiresAt": "2026-12-10T08:00:00.000Z",
  "user": { "id": 3, "firstName": "Pat", "lastName": "Lee", "role": "INVENTORY_CLERK",
            "defaultMenu": "OFFICE", "warehouseId": 1, "menus": ["OFFICE"] }
}
```
**Errors:** `{ "message": "..." }` — `400` validation, `401` bad credentials / no token, `403` role, `423` locked.

---

## Screen Requirements

### [View: Sign in] — route `login` · ![Sign in](../docs/ui/feature-1/login.png)
*   Company name heading, **Email** and **Password** fields, primary button **Sign in**.
*   Inline errors **"Email is required."**, **"Password is required."**; API errors in `<v-alert type="error">`.
*   No menu bar on this page.

### [View: Home / Menu select] — route `home` · ![Home](../docs/ui/feature-1/home-menu.png)
*   Large tiles **Office**, **Warehouse Floor**, **Truck** — only those allowed for the role.
*   Opens the user's `defaultMenu` automatically after sign in; Home is reachable from the menu bar.
*   Menu bar shows user name, role, warehouse, and **Sign out**.

---

## Definition of Done

*   [ ] FR-001 – FR-010 implemented; SC-001 – SC-003 met
*   [ ] Every Gherkin scenario has an automated test (Jest/supertest for API, Vitest for views)
*   [ ] `npm test` passes
*   [ ] `features/reference/api.md`, `data-model.md`, `behavior.md` updated
*   [ ] Permission matrix enforced by `requireRole` on every route added so far
*   [ ] Merged to `dev` through a pull request

## Out of Scope

*   Self-service password reset by email and multi-factor sign in
*   Single sign-on (Google/Microsoft)
*   Creating and editing employees ([Feature 7](feature-7-warehouse-worker-management.md))
