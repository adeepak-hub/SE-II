# C4 Level 2 — Containers

One browser SPA with three layouts calls one REST API. The API owns all rules and writes to one MySQL database.

![Containers](c4-container.png)

Editable source: [c4-container.drawio](c4-container.drawio)

```mermaid
C4Container
title Container Diagram — Warehouse System
Person(office, "Office Staff", "Manager, Inventory Clerk")
Person(floor, "Floor Staff", "Warehouse Worker, Shipping Clerk")
Person(driver, "Driver", "Truck menu")
System_Boundary(wms, "Warehouse System") {
  Container(spa, "Web SPA", "Vue 3, Vuetify, axios", "Office, Floor, and Truck layouts")
  Container(api, "Warehouse API", "Node.js, Express, Sequelize", "REST /warehouse, roles, workflows, ledger, PDFs")
  ContainerDb(db, "Warehouse Database", "MySQL 8", "All business data and sessions")
}
System_Ext(storesys, "Store Ordering System", "Electronic orders")
System_Ext(smtp, "Email Server", "Supplier order emails")
Rel(office, spa, "Uses", "HTTPS")
Rel(floor, spa, "Uses", "HTTPS")
Rel(driver, spa, "Uses", "HTTPS")
Rel(spa, api, "Calls", "JSON/HTTPS, Bearer token")
Rel(storesys, api, "Posts orders", "JSON/HTTPS, X-Api-Key")
Rel(api, db, "Reads and writes", "SQL")
Rel(api, smtp, "Sends PO emails", "SMTP/TLS")
UpdateLayoutConfig($c4ShapeInRow="3", $c4BoundaryInRow="1")
```

## Notes

- Dev ports: SPA `8082`, API `3200`, MySQL `3306` (same as the class Todo example).
- The SPA keeps only the session token in `localStorage`. Every rule is checked again by the API.
