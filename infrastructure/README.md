# Documentación de infraestructura

Esta carpeta describe la topología y las decisiones técnicas de CASTRUM. Sus documentos son especificaciones en desarrollo; no representan una configuración ejecutable de Docker Compose, Terraform ni de un proveedor cloud.

| Documento | Alcance | Estado |
|---|---|---|
| [Topología de plataforma](01-platform-topology.md) | Componentes y flujos lógicos. | Referencia conceptual; validar detalles al seleccionar proveedor. |
| [Redes y conectividad](02-networking.md) | Segmentación, rutas, entrada/salida y conectividad. | Diseño de referencia; implementación por proveedor pendiente. |
| [Almacenamiento](03-storage.md) | Persistencia, capacidad, retención y durabilidad. | Requisitos y ciclo de vida documentados; clases y dimensionamiento final pendientes. |
| [Gestión de secretos](04-secrets-management.md) | Entrega, acceso, rotación y auditoría de secretos. | Mecanismo inicial aprobado; servicio cloud y operación avanzada pendientes. |
| [Respaldos y recuperación](05-backup-and-restore.md) | Respaldo, restauración y pruebas de recuperación. | Política de referencia documentada; configuración y objetivos finales pendientes. |

Las decisiones de herramientas y estados se mantienen en el [Technology Stack](../architecture/01-technology-stack.md) y en los [ADR](../architecture/adr/README.md).
