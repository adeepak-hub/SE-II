# Warehouse System — Feature Catalog

OC Speckit feature specs for **David's Wholesale Warehouse System**. Each file is the source of truth for *what* one feature must do. Design docs (ADRs, NFRs, UI, C4) will be added on the `design-final` branch.

## Features

| ID | Feature | Area | Menu | Depends on | Status |
|---|---|---|---|---|---|
| 1 | [User Authentication & Access Control](feature-1-user-auth-access-control.md) | Security | All | — | Draft |
| 2 | [Company Management](feature-2-company-management.md) | Maintenance | Office | 1 | Draft |
| 3 | [Warehouse Management](feature-3-warehouse-management.md) (warehouses, slots/bins, doors) | Maintenance | Office | 1, 2 | Draft |
| 4 | [Item Catalog Management](feature-4-item-catalog-management.md) | Maintenance | Office / Floor lookup | 1, 3 | Draft |
| 5 | [Supplier Management](feature-5-supplier-management.md) (incl. item prices) | Maintenance | Office | 1, 4 | Draft |
| 6 | [Customer Management](feature-6-customer-management.md) (stores) | Maintenance | Office | 1 | Draft |
| 7 | [Warehouse Worker Management](feature-7-warehouse-worker-management.md) | Maintenance | Office (manager) | 1, 3 | Draft |
| 8 | [Delivery Route Management](feature-8-delivery-route-management.md) | Maintenance | Office | 3, 6, 7 | Draft |
| 9 | [Supplier Order Management](feature-9-supplier-order-management.md) | Operations — inbound | Office | 4, 5 | Draft |
| 10 | [Receiving](feature-10-receiving.md) | Operations — inbound | Floor | 9, 3 | Draft |
| 11 | [Put-away](feature-11-put-away.md) | Operations — inbound | Floor | 10 | Draft |
| 12 | [Customer Order Management](feature-12-customer-order-management.md) | Operations — outbound | Office / API | 4, 6, 8 | Draft |
| 13 | [Picking](feature-13-picking.md) | Operations — outbound | Floor | 12, 11 | Draft |
| 14 | [Shipping](feature-14-shipping.md) | Operations — outbound | Floor | 13 | Draft |
| 15 | [Load Truck](feature-15-load-truck.md) | Operations — outbound | Truck | 14, 8 | Draft |
| 16 | [Delivery](feature-16-delivery.md) | Operations — outbound | Truck | 15 | Draft |
| 17 | [Order Book Reports](feature-17-order-book-reports.md) | Reporting | Office | 4, 6 | Draft |
| 18 | [Inventory Counting](feature-18-inventory-counting.md) | Operations — inventory | Office / Floor | 3, 11 | Draft |

**Build order:** 1 → 2 → 3 → 4 → 5 → 6 → 7 → 8 → 9 → 10 → 11 → 12 → 13 → 14 → 15 → 16, then 17 and 18 in either order.

## Order flow

```text
Inbound:  Supplier Order (9) → Receive (10) → Put-away (11) → Inventory
          DRAFT → SUBMITTED → RECEIVING → RECEIVED → PUTTING_AWAY → PUT_AWAY

Outbound: Store Order (12) → Pick (13) → Ship + BOL (14) → Load (15) → Deliver (16)
          DRAFT → SUBMITTED → PICKING → PICKED → SHIPPED → LOADED → DELIVERED
```

## Requirements sections in each feature

Header · User Stories · Functional Requirements · Assumptions · Edge Cases · Success Criteria · Key Entities · Initial Data Model · Gherkin Acceptance Criteria (good and bad scenarios)
