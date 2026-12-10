# Quality attributes (Non-Functional Requirements)

App-wide quality bars for the Warehouse System. Feature specs say *what* to build; this table says *how good* it must be.

**Status meanings:** **Accepted** = in force, must not regress, verified as listed · **Accepted (minimal)** = thin bar in force · **Deferred** = documented target, not enforced yet · **Out of scope** = do not build for v1.

| Attribute | Target | Approach | How we verify | Status | Links |
|---|---|---|---|---|---|
| **Security — access** | **100%** of protected routes return `401` without a session and `403` for a disallowed role; **0** cross-warehouse reads/writes in tests | `authenticate` + `requireRole` middleware; warehouse-scoped queries | Jest + supertest role matrix test per route | Accepted | [ADR-0002](../adr/0002-security-and-role-based-access.md), [Feature 1](../../features/feature-1-user-auth-access-control.md) |
| **Security — secrets** | **0** plain-text passwords or store API keys in DB or logs; lockout after **5** failed sign ins / 15 min | bcrypt hashes; log redaction | Unit tests on models and logger | Accepted | [ADR-0002](../adr/0002-security-and-role-based-access.md) |
| **Data integrity** | Inventory balance = Σ ledger for **100%** of (item, location); **0** negative balances; **0** duplicate SKU/UPC/PO/order/BOL numbers | DB unique + check constraints; ledger service; DB transactions | Invariant test after every inventory feature suite | Accepted | [ADR-0003](../adr/0003-mysql-relational-database.md), [ADR-0004](../adr/0004-inventory-transaction-ledger.md) |
| **Correctness of money** | Line and order totals correct to **$0.01** for all tested discounts | `DECIMAL(10,2)`; round half-up once per line | Jest cases in Features 12, 14, 17 | Accepted | [Feature 12](../../features/feature-12-customer-order-management.md) |
| **Performance — handheld** | Scan → response **p95 < 500 ms**, **p99 < 1 s** on warehouse Wi-Fi with 25 concurrent handhelds | Indexed lookups by UPC and location code; small JSON payloads | k6 load script against seeded DB (manual before release) | Deferred | [ADR-0006](../adr/0006-responsive-spa-for-handhelds.md) |
| **Performance — office** | List pages **< 2 s** for 5,000 items; order book preview **< 3 s** | Server-side paging (25–100 rows) | Manual timing with seed of 5,000 items | Deferred | [Feature 17](../../features/feature-17-order-book-reports.md) |
| **Availability** | **99%** during operating hours (Mon–Sat 4 am–8 pm); planned maintenance outside hours | Single API server + nightly DB backup; restart on failure (systemd) | Uptime monitor (future) | Deferred | [ADR-0001](../adr/0001-client-server-web-architecture.md) |
| **Recoverability** | Nightly MySQL backup kept **14 days**; restore tested **once per quarter**; RPO 24 h, RTO 4 h | `mysqldump` cron to separate disk | Restore drill checklist | Deferred | — |
| **Scalability** | Up to **3** warehouses, **50** concurrent users, **20,000** items, **500** store orders/day without redesign | Warehouse-scoped data; indexed tables | Load test (future) | Deferred | [ADR-0003](../adr/0003-mysql-relational-database.md) |
| **Usability — floor** | New worker completes receive, put-away, and pick tasks after **≤ 30 min** training; **≤ 2** taps per scan task besides scanning; text ≥ 18 px, buttons ≥ 48 px | Single-task Floor layout; auto-focus scan field | Walkthrough with a new user | Accepted (minimal) | [ADR-0006](../adr/0006-responsive-spa-for-handhelds.md), [UI](../ui/README.md) |
| **Usability — office** | Enter a 20-line store order in **≤ 4 min**; all labels match Screen Requirements (**100%**) | SKU entry field + Enter; Vuetify data tables | Vitest label tests; timed walkthrough | Accepted (minimal) | [Feature 12](../../features/feature-12-customer-order-management.md) |
| **Accessibility** | WCAG 2.2 **AA** for Office screens; **0** unlabeled icon buttons | Vuetify semantics; `aria-label` on icons | axe check in Vitest (future) | Deferred | — |
| **Auditability** | **100%** of inventory changes, order status changes, and price changes record user + time | Ledger, status history, price history tables | Tests in Features 4, 9–16, 18 | Accepted | [ADR-0004](../adr/0004-inventory-transaction-ledger.md), [ADR-0005](../adr/0005-order-status-state-machines.md) |
| **Observability** | **100%** of unhandled errors logged with request id; access log kept **30 days** | Winston + daily rotate | Logs present in test runs | Accepted (minimal) | — |
| **Maintainability** | **100%** of Gherkin scenarios mapped to tests before merge; `npm test` green on `dev`; feature PRs reviewed | Speckit features + Cursor rules + CI | Definition of Done checklist; GitHub Actions | Accepted | [features/README](../../features/README.md) |
| **Interoperability** | Electronic store orders accepted as JSON over HTTPS with API key; idempotent per store PO | `POST /warehouse/electronic-orders` | Jest tests in Feature 12 | Accepted | [Feature 12](../../features/feature-12-customer-order-management.md) |
| **Portability** | Runs on Windows/macOS dev machines with XAMPP and on a Linux server | Node 20+, MySQL 8, env-based config | Team runs app on both OSes | Accepted (minimal) | [C4 deployment](../arch_diagrams/c4-deployment.md) |
| **Internationalization** | English (en-US) and US dollars only | — | — | Out of scope | — |
| **Offline operation** | No offline mode for handhelds | Wi-Fi required on floor; Truck retries unsent saves | — | Out of scope | [ADR-0006](../adr/0006-responsive-spa-for-handhelds.md) |

## Feature-local quality bars

| Feature | Bar |
|---|---|
| [10 Receiving](../../features/feature-10-receiving.md) | Recording a scanned case < 1 s (SC-001) |
| [11 Put-away](../../features/feature-11-put-away.md) | 95% of tasks confirmed < 60 s (SC-002) |
| [13 Picking](../../features/feature-13-picking.md) | ≥ 60 lines/hour (SC-002) |
| [17 Order Book](../../features/feature-17-order-book-reports.md) | Preview < 3 s for 5,000 items (FR-007) |

## Changing a bar

1. Edit the row (prefer a number in **Target**).
2. If the **Approach** changes, write or update an ADR and link it.
3. Promoting **Deferred → Accepted** needs the verification in **How we verify** to exist and pass.
