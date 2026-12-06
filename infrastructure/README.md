# Documentación de infraestructura

Esta carpeta describe la topología y las decisiones técnicas de CASTRUM. Sus documentos son especificaciones en desarrollo; no representan una configuración ejecutable de Docker Compose, Terraform ni de un proveedor cloud.

| Documento | Alcance | Estado |
|---|---|---|
| [Topología de plataforma](01-platform-topology.md) | Componentes y flujos lógicos. | Referencia conceptual; validar detalles al seleccionar proveedor. |
| [Redes y conectividad](02-networking.md) | Segmentación, rutas, entrada/salida y conectividad. | Diseño pendiente. |
| [Almacenamiento](03-storage.md) | Persistencia, capacidad, retención y durabilidad. | Diseño pendiente. |
| [Gestión de secretos](04-secrets-management.md) | Entrega, acceso, rotación y auditoría de secretos. | Diseño pendiente. |
| [Respaldos y recuperación](05-backup-and-restore.md) | Respaldo, restauración y pruebas de recuperación. | Diseño pendiente. |

Las decisiones de herramientas y estados se mantienen en el [Technology Stack](../architecture/01-technology-stack.md) y en los [ADR](../architecture/adr/README.md).
