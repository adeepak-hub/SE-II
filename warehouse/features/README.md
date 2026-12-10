# Warehouse System — Feature Catalog

OC Speckit feature specs for **David's Wholesale Warehouse System**. Each file is the source of truth for *what* one feature must do. Design docs (ADRs, NFRs, UI, C4) are in [`../docs/`](../docs/README.md).

## Features

| ID | Feature | Area | Menu | Depends on | Status |
|---|---|---|---|---|---|
| 1 | [User Authentication & Access Control](feature-1-user-auth-access-control.md) | Security | All | — | Ready |
| 2 | [Company Management](feature-2-company-management.md) | Maintenance | Office | 1 | Ready |
| 3 | [Warehouse Management](feature-3-warehouse-management.md) (warehouses, slots/bins, doors) | Maintenance | Office | 1, 2 | Ready |
| 4 | [Item Catalog Management](feature-4-item-catalog-management.md) | Maintenance | Office / Floor lookup | 1, 3 | Ready |
| 5 | [Supplier Management](feature-5-supplier-management.md) (incl. item prices) | Maintenance | Office | 1, 4 | Ready |
| 6 | [Customer Management](feature-6-customer-management.md) (stores) | Maintenance | Office | 1 | Ready |
| 7 | [Warehouse Worker Management](feature-7-warehouse-worker-management.md) | Maintenance | Office (manager) | 1, 3 | Ready |
| 8 | [Delivery Route Management](feature-8-delivery-route-management.md) | Maintenance | Office | 3, 6, 7 | Ready |
| 9 | [Supplier Order Management](feature-9-supplier-order-management.md) | Operations — inbound | Office | 4, 5 | Ready |
| 10 | [Receiving](feature-10-receiving.md) | Operations — inbound | Floor | 9, 3 | Ready |
| 11 | [Put-away](feature-11-put-away.md) | Operations — inbound | Floor | 10 | Ready |
| 12 | [Customer Order Management](feature-12-customer-order-management.md) | Operations — outbound | Office / API | 4, 6, 8 | Ready |
| 13 | [Picking](feature-13-picking.md) | Operations — outbound | Floor | 12, 11 | Ready |
| 14 | [Shipping](feature-14-shipping.md) | Operations — outbound | Floor | 13 | Ready |
| 15 | [Load Truck](feature-15-load-truck.md) | Operations — outbound | Truck | 14, 8 | Ready |
| 16 | [Delivery](feature-16-delivery.md) | Operations — outbound | Truck | 15 | Ready |
| 17 | [Order Book Reports](feature-17-order-book-reports.md) | Reporting | Office | 4, 6 | Ready |
| 18 | [Inventory Counting](feature-18-inventory-counting.md) | Operations — inventory | Office / Floor | 3, 11 | Ready |

**Build order:** 1 → 2 → 3 → 4 → 5 → 6 → 7 → 8 → 9 → 10 → 11 → 12 → 13 → 14 → 15 → 16, then 17 and 18 in either order.

## Order flow

```text
Inbound:  Supplier Order (9) → Receive (10) → Put-away (11) → Inventory
          DRAFT → SUBMITTED → RECEIVING → RECEIVED → PUTTING_AWAY → PUT_AWAY

Outbound: Store Order (12) → Pick (13) → Ship + BOL (14) → Load (15) → Deliver (16)
          DRAFT → SUBMITTED → PICKING → PICKED → SHIPPED → LOADED → DELIVERED
```

## Conventions used by every feature

| Topic | Rule |
|---|---|
| API prefix | `/warehouse/…`, flat JSON, errors `{ "message": "…" }` ([ADR-0001](../docs/adr/0001-client-server-web-architecture.md)) |
| Auth | Bearer token from Feature 1; `401` no/expired session, `403` role not allowed, `404` not found **or** another warehouse's record ([ADR-0002](../docs/adr/0002-security-and-role-based-access.md)) |
| Roles | `MANAGER`, `INVENTORY_CLERK`, `WAREHOUSE_WORKER`, `SHIPPING_CLERK`, `DRIVER` |
| Menus | **Office** (desktop), **Warehouse Floor** and **Truck** (handheld) ([ADR-0006](../docs/adr/0006-responsive-spa-for-handhelds.md)) |
| Quantities | Inventory and store orders in **units**; supplier orders in **cases** |
| Inventory changes | Only through the inventory ledger service ([ADR-0004](../docs/adr/0004-inventory-transaction-ledger.md)) |
| Statuses | Changed only through the order state machines ([ADR-0005](../docs/adr/0005-order-status-state-machines.md)) |
| Sections | Header · User Stories · Functional Requirements · Assumptions · Edge Cases · Success Criteria · Key Entities · Initial Data Model · Gherkin AC · Data Ownership · API Requirements · Screen Requirements · Definition of Done · Out of Scope |

## Living reference

[`reference/`](reference/README.md) describes what exists on `dev` after features merge. It is empty until implementation starts.
