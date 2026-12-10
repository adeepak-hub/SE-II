# Invoicing System — Feature Specs (OC Speckit)

**Project:** Practice Project – Invoicing System (CMSC-2313 Software Engineering II)
**Author:** Amith Deepak
**Created:** 2026-12-10
**Status:** Draft for review

The Invoicing System lets a small business bill its customers: keep customers and the products/services it sells, create and send invoices, record payments and credits, follow up on overdue balances, and report on what is owed and what was sold.

## Users and roles

| Role | Who | Can do |
|---|---|---|
| `ADMIN` | Owner / office manager | Everything, including users, company settings and tax rates |
| `BILLING` | Billing clerk | Customers, products, invoices, payments, credit memos, recurring invoices, statements |
| `VIEWER` | Accountant / bookkeeper | Read-only access to all records and reports |

## Feature catalog

| # | Feature | Type | Spec |
|---|---|---|---|
| 1 | User Authentication & Access Control | Platform | [feature-1-user-auth-access-control.md](feature-1-user-auth-access-control.md) |
| 2 | User Management | Maintenance | [feature-2-user-management.md](feature-2-user-management.md) |
| 3 | Company Settings | Maintenance | [feature-3-company-settings.md](feature-3-company-settings.md) |
| 4 | Tax Rate Management | Maintenance | [feature-4-tax-rate-management.md](feature-4-tax-rate-management.md) |
| 5 | Customer Management | Maintenance | [feature-5-customer-management.md](feature-5-customer-management.md) |
| 6 | Product & Service Catalog | Maintenance | [feature-6-product-service-catalog.md](feature-6-product-service-catalog.md) |
| 7 | Create & Edit Draft Invoices | Operational | [feature-7-draft-invoices.md](feature-7-draft-invoices.md) |
| 8 | Invoice Lifecycle (Finalize, Void, Duplicate) | Operational | [feature-8-invoice-lifecycle.md](feature-8-invoice-lifecycle.md) |
| 9 | Invoice PDF & Email Delivery | Operational | [feature-9-invoice-pdf-email.md](feature-9-invoice-pdf-email.md) |
| 10 | Payment Recording | Operational | [feature-10-payment-recording.md](feature-10-payment-recording.md) |
| 11 | Credit Memos | Operational | [feature-11-credit-memos.md](feature-11-credit-memos.md) |
| 12 | Recurring Invoices | Operational | [feature-12-recurring-invoices.md](feature-12-recurring-invoices.md) |
| 13 | Overdue Reminders & Late Fees | Operational | [feature-13-overdue-reminders-late-fees.md](feature-13-overdue-reminders-late-fees.md) |
| 14 | Customer Statements | Operational | [feature-14-customer-statements.md](feature-14-customer-statements.md) |
| 15 | Reports & Dashboard | Reporting | [feature-15-reports-dashboard.md](feature-15-reports-dashboard.md) |

Build order: 1 → 2 → 3 → 4 → 5 → 6 → 7 → 8 → 9 → 10 → 11 → 12 → 13 → 14 → 15.

## Conventions used in every feature

- **API prefix:** `/invoicing`. JSON in and out. Errors return `{ "message": "..." }`.
- **Auth:** Bearer token from Feature 1 on every endpoint except sign-in. Missing or expired token → `401`. Wrong role → `403`.
- **Money:** stored as `DECIMAL(12,2)` in US dollars; every calculated amount is rounded to cents, half-up.
- **Dates:** `DATE` values are `YYYY-MM-DD` in the company time zone (Feature 3).
- **Deletes:** records that appear on a finalized invoice are deactivated, never deleted.
- **Invoice status:** `DRAFT` → `SENT` → `PARTIAL` → `PAID`, or `VOID`. *Overdue* is calculated (`dueDate` < today and `balanceDue` > 0), not stored.
