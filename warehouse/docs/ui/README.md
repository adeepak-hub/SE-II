# UI Design — Warehouse System

Screen designs for every feature. **Office** screens use the desktop layout. **Warehouse Floor** and **Truck** screens use the handheld layout ([ADR-0006](../adr/0006-responsive-spa-for-handhelds.md)). Each feature's **Screen Requirements** links to its images here. The Markdown spec is the source of truth if an image and the spec ever disagree.

## Screen hierarchy

![Screen hierarchy](screen-hierarchy.png)

Menus follow Prof. North's *Menus and Screens* design: **Sign in → Home → Office** (Company, Warehouse, Items, Suppliers, Stores), **Warehouse Floor** (Supplier Orders, Store Orders, Inventory), and **Truck** (Load, Route, Deliver). Each role sees only the menus it may open (Feature 1).

## Screen flow

![Screen flow](screen-flow.png)

## Screens by feature

| Feature | Screen | Image |
|---|---|---|
| [1 — User Authentication & Access Control](../../features/feature-1-user-auth-access-control.md) | Warehouse Floor menu (handheld) | [feature-1/floor-menu.png](feature-1/floor-menu.png) |
| [1 — User Authentication & Access Control](../../features/feature-1-user-auth-access-control.md) | Home — menu select | [feature-1/home-menu.png](feature-1/home-menu.png) |
| [1 — User Authentication & Access Control](../../features/feature-1-user-auth-access-control.md) | Sign in | [feature-1/login.png](feature-1/login.png) |
| [1 — User Authentication & Access Control](../../features/feature-1-user-auth-access-control.md) | Truck menu (handheld) | [feature-1/truck-menu.png](feature-1/truck-menu.png) |
| [2 — Company Management](../../features/feature-2-company-management.md) | Company Info | [feature-2/company-info.png](feature-2/company-info.png) |
| [3 — Warehouse Management](../../features/feature-3-warehouse-management.md) | Locations (slots & bins) | [feature-3/locations.png](feature-3/locations.png) |
| [3 — Warehouse Management](../../features/feature-3-warehouse-management.md) | Warehouse Edit + Doors | [feature-3/warehouse-edit.png](feature-3/warehouse-edit.png) |
| [3 — Warehouse Management](../../features/feature-3-warehouse-management.md) | Warehouses | [feature-3/warehouse-list.png](feature-3/warehouse-list.png) |
| [4 — Item Catalog Management](../../features/feature-4-item-catalog-management.md) | Item Edit | [feature-4/item-edit.png](feature-4/item-edit.png) |
| [4 — Item Catalog Management](../../features/feature-4-item-catalog-management.md) | Items | [feature-4/item-list.png](feature-4/item-list.png) |
| [5 — Supplier Management](../../features/feature-5-supplier-management.md) | Supplier Edit — Item Prices | [feature-5/supplier-edit.png](feature-5/supplier-edit.png) |
| [5 — Supplier Management](../../features/feature-5-supplier-management.md) | Suppliers | [feature-5/supplier-list.png](feature-5/supplier-list.png) |
| [6 — Customer Management](../../features/feature-6-customer-management.md) | Store Edit | [feature-6/customer-edit.png](feature-6/customer-edit.png) |
| [6 — Customer Management](../../features/feature-6-customer-management.md) | Stores | [feature-6/customer-list.png](feature-6/customer-list.png) |
| [7 — Warehouse Worker Management](../../features/feature-7-warehouse-worker-management.md) | Employee Add/Edit | [feature-7/employee-edit.png](feature-7/employee-edit.png) |
| [7 — Warehouse Worker Management](../../features/feature-7-warehouse-worker-management.md) | Employees | [feature-7/employee-list.png](feature-7/employee-list.png) |
| [8 — Delivery Route Management](../../features/feature-8-delivery-route-management.md) | Route Edit + Stops | [feature-8/route-edit.png](feature-8/route-edit.png) |
| [8 — Delivery Route Management](../../features/feature-8-delivery-route-management.md) | Routes | [feature-8/route-list.png](feature-8/route-list.png) |
| [9 — Supplier Order Management](../../features/feature-9-supplier-order-management.md) | Generate Orders dialog | [feature-9/generate-orders.png](feature-9/generate-orders.png) |
| [9 — Supplier Order Management](../../features/feature-9-supplier-order-management.md) | Supplier Order Edit | [feature-9/supplier-order-edit.png](feature-9/supplier-order-edit.png) |
| [9 — Supplier Order Management](../../features/feature-9-supplier-order-management.md) | Supplier Orders | [feature-9/supplier-order-list.png](feature-9/supplier-order-list.png) |
| [10 — Receiving](../../features/feature-10-receiving.md) | Receive — Reconcile (handheld) | [feature-10/receive-reconcile.png](feature-10/receive-reconcile.png) |
| [10 — Receiving](../../features/feature-10-receiving.md) | Receive — Scan (handheld) | [feature-10/receive-scan.png](feature-10/receive-scan.png) |
| [10 — Receiving](../../features/feature-10-receiving.md) | Receive — Start (handheld) | [feature-10/receive-start.png](feature-10/receive-start.png) |
| [11 — Put-away](../../features/feature-11-put-away.md) | Find Empty Location (handheld) | [feature-11/find-empty-location.png](feature-11/find-empty-location.png) |
| [11 — Put-away](../../features/feature-11-put-away.md) | Find Item (handheld) | [feature-11/find-item.png](feature-11/find-item.png) |
| [11 — Put-away](../../features/feature-11-put-away.md) | Put Away — Direct (handheld) | [feature-11/putaway-direct.png](feature-11/putaway-direct.png) |
| [11 — Put-away](../../features/feature-11-put-away.md) | Put Away — Next order (handheld) | [feature-11/putaway-next-order.png](feature-11/putaway-next-order.png) |
| [12 — Customer Order Management](../../features/feature-12-customer-order-management.md) | Store Order Edit | [feature-12/customer-order-edit.png](feature-12/customer-order-edit.png) |
| [12 — Customer Order Management](../../features/feature-12-customer-order-management.md) | Store Orders | [feature-12/customer-order-list.png](feature-12/customer-order-list.png) |
| [13 — Picking](../../features/feature-13-picking.md) | Pick — Direct (handheld) | [feature-13/pick-direct.png](feature-13/pick-direct.png) |
| [13 — Picking](../../features/feature-13-picking.md) | Pick — Select order (handheld) | [feature-13/pick-select.png](feature-13/pick-select.png) |
| [14 — Shipping](../../features/feature-14-shipping.md) | Bill of Lading (PDF) | [feature-14/bill-of-lading.png](feature-14/bill-of-lading.png) |
| [14 — Shipping](../../features/feature-14-shipping.md) | Ship — Confirm (handheld) | [feature-14/ship-confirm.png](feature-14/ship-confirm.png) |
| [15 — Load Truck](../../features/feature-15-load-truck.md) | Load — Route (handheld) | [feature-15/load-route.png](feature-15/load-route.png) |
| [15 — Load Truck](../../features/feature-15-load-truck.md) | Load — Scan BOLs (handheld) | [feature-15/load-scan.png](feature-15/load-scan.png) |
| [16 — Delivery](../../features/feature-16-delivery.md) | Deliver — Record stop (handheld) | [feature-16/delivery-record.png](feature-16/delivery-record.png) |
| [16 — Delivery](../../features/feature-16-delivery.md) | Deliver — Stops (handheld) | [feature-16/delivery-stops.png](feature-16/delivery-stops.png) |
| [17 — Order Book Reports](../../features/feature-17-order-book-reports.md) | Order Book report | [feature-17/order-book.png](feature-17/order-book.png) |
| [18 — Inventory Counting](../../features/feature-18-inventory-counting.md) | Count — Entry (handheld) | [feature-18/count-entry.png](feature-18/count-entry.png) |
| [18 — Inventory Counting](../../features/feature-18-inventory-counting.md) | Count — Review & Post | [feature-18/count-review.png](feature-18/count-review.png) |
| [18 — Inventory Counting](../../features/feature-18-inventory-counting.md) | Inventory Counts + Start Count | [feature-18/count-start.png](feature-18/count-start.png) |

## Gallery

### Feature 1 — User Authentication & Access Control

**Warehouse Floor menu (handheld)**

![Warehouse Floor menu (handheld)](feature-1/floor-menu.png)

**Home — menu select**

![Home — menu select](feature-1/home-menu.png)

**Sign in**

![Sign in](feature-1/login.png)

**Truck menu (handheld)**

![Truck menu (handheld)](feature-1/truck-menu.png)

### Feature 2 — Company Management

**Company Info**

![Company Info](feature-2/company-info.png)

### Feature 3 — Warehouse Management

**Locations (slots & bins)**

![Locations (slots & bins)](feature-3/locations.png)

**Warehouse Edit + Doors**

![Warehouse Edit + Doors](feature-3/warehouse-edit.png)

**Warehouses**

![Warehouses](feature-3/warehouse-list.png)

### Feature 4 — Item Catalog Management

**Item Edit**

![Item Edit](feature-4/item-edit.png)

**Items**

![Items](feature-4/item-list.png)

### Feature 5 — Supplier Management

**Supplier Edit — Item Prices**

![Supplier Edit — Item Prices](feature-5/supplier-edit.png)

**Suppliers**

![Suppliers](feature-5/supplier-list.png)

### Feature 6 — Customer Management

**Store Edit**

![Store Edit](feature-6/customer-edit.png)

**Stores**

![Stores](feature-6/customer-list.png)

### Feature 7 — Warehouse Worker Management

**Employee Add/Edit**

![Employee Add/Edit](feature-7/employee-edit.png)

**Employees**

![Employees](feature-7/employee-list.png)

### Feature 8 — Delivery Route Management

**Route Edit + Stops**

![Route Edit + Stops](feature-8/route-edit.png)

**Routes**

![Routes](feature-8/route-list.png)

### Feature 9 — Supplier Order Management

**Generate Orders dialog**

![Generate Orders dialog](feature-9/generate-orders.png)

**Supplier Order Edit**

![Supplier Order Edit](feature-9/supplier-order-edit.png)

**Supplier Orders**

![Supplier Orders](feature-9/supplier-order-list.png)

### Feature 10 — Receiving

**Receive — Reconcile (handheld)**

![Receive — Reconcile (handheld)](feature-10/receive-reconcile.png)

**Receive — Scan (handheld)**

![Receive — Scan (handheld)](feature-10/receive-scan.png)

**Receive — Start (handheld)**

![Receive — Start (handheld)](feature-10/receive-start.png)

### Feature 11 — Put-away

**Find Empty Location (handheld)**

![Find Empty Location (handheld)](feature-11/find-empty-location.png)

**Find Item (handheld)**

![Find Item (handheld)](feature-11/find-item.png)

**Put Away — Direct (handheld)**

![Put Away — Direct (handheld)](feature-11/putaway-direct.png)

**Put Away — Next order (handheld)**

![Put Away — Next order (handheld)](feature-11/putaway-next-order.png)

### Feature 12 — Customer Order Management

**Store Order Edit**

![Store Order Edit](feature-12/customer-order-edit.png)

**Store Orders**

![Store Orders](feature-12/customer-order-list.png)

### Feature 13 — Picking

**Pick — Direct (handheld)**

![Pick — Direct (handheld)](feature-13/pick-direct.png)

**Pick — Select order (handheld)**

![Pick — Select order (handheld)](feature-13/pick-select.png)

### Feature 14 — Shipping

**Bill of Lading (PDF)**

![Bill of Lading (PDF)](feature-14/bill-of-lading.png)

**Ship — Confirm (handheld)**

![Ship — Confirm (handheld)](feature-14/ship-confirm.png)

### Feature 15 — Load Truck

**Load — Route (handheld)**

![Load — Route (handheld)](feature-15/load-route.png)

**Load — Scan BOLs (handheld)**

![Load — Scan BOLs (handheld)](feature-15/load-scan.png)

### Feature 16 — Delivery

**Deliver — Record stop (handheld)**

![Deliver — Record stop (handheld)](feature-16/delivery-record.png)

**Deliver — Stops (handheld)**

![Deliver — Stops (handheld)](feature-16/delivery-stops.png)

### Feature 17 — Order Book Reports

**Order Book report**

![Order Book report](feature-17/order-book.png)

### Feature 18 — Inventory Counting

**Count — Entry (handheld)**

![Count — Entry (handheld)](feature-18/count-entry.png)

**Count — Review & Post**

![Count — Review & Post](feature-18/count-review.png)

**Inventory Counts + Start Count**

![Inventory Counts + Start Count](feature-18/count-start.png)

## How these were made

Each screen is an HTML/CSS mockup in the Vuetify style the app will use, captured as a PNG. To change a screen, update the feature's Screen Requirements first, then the mockup.
