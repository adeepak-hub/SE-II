# C4 Deployment

Browsers on office PCs, warehouse handheld scanners, and driver handhelds load the SPA from Apache on the warehouse server. Apache passes `/warehouse` API calls to Node.js. MySQL runs on the same server.

![Deployment](c4-deployment.png)

Editable source: [c4-deployment.drawio](c4-deployment.drawio)

```mermaid
C4Deployment
title Deployment Diagram — Warehouse System
Deployment_Node(pc, "Office PC", "Windows, Chrome/Edge") {
  Container(spa_o, "Web SPA — Office layout", "Browser")
}
Deployment_Node(hh, "Handheld Scanner", "Android, Chrome") {
  Container(spa_f, "Web SPA — Floor layout", "Browser")
}
Deployment_Node(dh, "Driver Handheld", "Android, Chrome") {
  Container(spa_t, "Web SPA — Truck layout", "Browser")
}
Deployment_Node(srv, "Warehouse Server", "Ubuntu Linux") {
  Container(apache, "Apache HTTP Server", "Apache 2.4", "Static SPA + reverse proxy + TLS")
  Container(api, "Warehouse API", "Node.js 20", "Port 3200")
  ContainerDb(db, "Warehouse Database", "MySQL 8", "Port 3306")
}
System_Ext(smtp, "Email Server")
System_Ext(storesys, "Store Ordering System")
Rel(spa_o, apache, "HTTPS 443", "Office LAN")
Rel(spa_f, apache, "HTTPS 443", "Warehouse Wi-Fi")
Rel(spa_t, apache, "HTTPS 443", "Cellular")
Rel(storesys, apache, "HTTPS 443", "Internet")
Rel(apache, api, "HTTP 3200")
Rel(api, db, "TCP 3306")
Rel(api, smtp, "SMTP 587")
```

## Ports

| Node | Service | Port |
|---|---|---|
| Warehouse Server | Apache (SPA, TLS) | 443 |
| Warehouse Server | Warehouse API | 3200 (localhost only) |
| Warehouse Server | MySQL | 3306 (localhost only) |

## Notes

- **Classroom / XAMPP:** the server and an office PC can be the same laptop (`localhost:8082` SPA, `localhost:3200` API).
- Nightly `mysqldump` backup to a separate disk ([NFR](../nfr/quality-attributes.md) Recoverability).
