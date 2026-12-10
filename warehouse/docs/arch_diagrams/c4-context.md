# C4 Level 1 — System context

The Warehouse System is the system of record for David's Wholesale. Office staff, floor staff, and drivers use it in a browser. Store systems send orders to it, and it emails purchase orders to suppliers.

![System context](c4-context.png)

Editable source: [c4-context.drawio](c4-context.drawio)

```mermaid
C4Context
title System Context — Warehouse System
Person(office, "Office Staff", "Manager, Inventory Clerk")
Person(floor, "Floor Staff", "Warehouse Worker, Shipping Clerk")
Person(driver, "Driver", "Loads trucks, delivers to stores")
System(wms, "Warehouse System", "Items, locations, inventory, supplier and store orders, routes, deliveries")
System_Ext(storesys, "Store Ordering System", "Sends electronic orders")
System_Ext(smtp, "Email Server", "Delivers supplier order emails")
Person_Ext(supplier, "Supplier", "Receives purchase orders")
Person_Ext(store, "Store Staff", "Receives deliveries, signs BOL")
Rel(office, wms, "Uses", "HTTPS")
Rel(floor, wms, "Scans and confirms tasks", "HTTPS, handheld")
Rel(driver, wms, "Loads and records deliveries", "HTTPS, handheld")
Rel(storesys, wms, "Sends store orders", "JSON/HTTPS + API key")
Rel(wms, smtp, "Sends supplier order PDFs", "SMTP")
Rel(smtp, supplier, "Delivers purchase orders", "Email")
Rel(driver, store, "Delivers goods, gets BOL signed")
UpdateLayoutConfig($c4ShapeInRow="4", $c4BoundaryInRow="1")
```

## Notes

- Supplier orders go out by email or print (Feature 9). Suppliers do not log in.
- Stores either call or fax orders to the office (entered in Feature 12) or send them electronically.
