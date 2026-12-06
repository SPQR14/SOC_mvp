# CASTRUM: Gestión de secretos

## Estado

```text
Mecanismo inicial aprobado; servicio cloud y operación avanzada pendientes
```

## Alcance

Definir cómo se crean, almacenan, entregan, rotan, revocan, auditan y recuperan los secretos utilizados por CASTRUM y las capacidades SPQR-INTELL. Este documento no selecciona un servicio administrado de AWS o GCP ni constituye una configuración ejecutable.

## Decisiones y límites vigentes

- Docker Secrets está aprobado para la etapa inicial, según la [topología de CASTRUM](01-platform-topology.md) y ADR-002.
- HashiCorp Vault permanece como evaluación futura para MSSP y operación avanzada; no se considera desplegado.
- El servicio administrado de secretos de AWS o GCP no está seleccionado.
- No almacenar secretos, claves privadas, tokens ni credenciales reales en el repositorio, archivos de ejemplo, imágenes, logs o documentación.
- Las credenciales de la API de modelos y de los conectores por tenant requieren controles de acceso, egreso, rotación y auditoría antes de producción.
- El modelo fundacional no recibe credenciales de clientes. Las operaciones autorizadas se median en la aplicación mediante conectores por tenant, conforme a ADR-018.

## Inventario y protección

| Secreto o material | Uso | Requisitos |
|---|---|---|
| Credenciales de servicios | Integraciones entre Wazuh, OpenSearch, TheHive, Cortex, Shuffle y otros componentes | Identidad por servicio y privilegio mínimo; evitar credenciales compartidas cuando el componente permita identidades separadas. |
| Credencial de API de modelo | Acceso de CONSILIUM al proveedor aprobado | Acceso exclusivo desde el componente autorizado; limitar el egreso; auditar uso sin registrar el valor del secreto. Proveedor y API siguen pendientes. |
| Identidades de conectores por tenant | Consultas autorizadas a cuentas o proyectos de clientes | Aislar por tenant, permisos mínimos y alcance documentado; nunca entregar credenciales al modelo ni reutilizarlas entre clientes. El mecanismo de identidad depende del proveedor. |
| Material privado de Step-CA | Emisión de certificados internos | Tratar como activo crítico; acceso administrativo restringido y respaldo separado, protegido y probado. |
| Llaves de cifrado y recuperación | Protección de datos, respaldos y material criptográfico | Separar responsabilidades y documentar quién puede acceder y cómo se recuperan sin exponerlas en el mismo medio protegido. |
| Credenciales de administración | Operación de CASTRUM y sus recursos cloud | Limitar a operadores autorizados, proteger con controles de identidad y MFA disponibles, y registrar cambios y accesos. |

## Requisitos del ciclo de vida

1. **Alta:** asignar responsable, servicio consumidor, entorno, tenant o alcance global, clasificación, permisos y fecha o condición de expiración.
2. **Entrega:** entregar el secreto solo al proceso autorizado mediante el mecanismo aprobado. No incorporarlo a imágenes, código fuente, argumentos de comandos o logs.
3. **Uso:** limitar lectura y uso al mínimo necesario. Las aplicaciones deben evitar registrar valores y fallar de manera segura si falta una credencial.
4. **Rotación:** definir frecuencia o evento disparador por tipo de secreto, dependencias, procedimiento de cambio y validación posterior.
5. **Revocación:** invalidar credenciales ante compromiso, fin de uso o cambio de tenant y comprobar que las copias activas dejaron de ser válidas.
6. **Auditoría:** registrar creación, lectura administrativa, rotación, cambio de permisos y revocación sin guardar el valor del secreto.
7. **Respaldo y recuperación:** proteger solo el material necesario para recuperar servicios. Separar permisos y medio de respaldo, y probar el procedimiento sin exponer credenciales.

## Uso de Docker Secrets en la etapa inicial

Docker Secrets es el mecanismo vigente para entregar secretos a servicios que los requieren. Antes de desplegar cada servicio se debe validar cómo se configura su secreto, qué identidades pueden leerlo, sus permisos y su comportamiento durante recreación, respaldo y recuperación. No asumir que el mecanismo por sí solo resuelve cifrado en reposo, rotación automática, auditoría centralizada o aislamiento multi-tenant.

La configuración concreta de Docker Compose y la protección del host deben definirse en el diseño de despliegue. Los secretos de producción no se deben probar ni persistir en el repositorio público.

## Controles para producción

- Definir separación entre desarrollo, pruebas y producción; no reutilizar secretos entre entornos.
- Acordar un responsable operativo y una ruta de respuesta a exposición o compromiso.
- Validar rotación y revocación de credenciales de servicios, API y conectores por tenant.
- Seleccionar y configurar el mecanismo cloud de almacenamiento/entrega, junto con su auditoría, alta disponibilidad y costos.
- Definir la custodia, recuperación y rotación de la clave privada de Step-CA y de las llaves que protegen respaldos.
- Evaluar la migración a un gestor dedicado cuando los requisitos de MSSP, auditoría o rotación excedan la etapa inicial; HashiCorp Vault es una opción futura, no una decisión.

## Temas por definir

- Proveedor cloud, servicio de gestión de secretos, región y separación de cuentas/proyectos.
- Integración operativa entre Docker Compose, el servicio seleccionado y las identidades de workloads.
- Cifrado en reposo, políticas de acceso, auditoría, rotación automática y alertas disponibles.
- Calendario de rotación por clase de secreto y compatibilidad con los servicios consumidores.
- Aislamiento y ciclo de vida de credenciales por tenant.
- Procedimientos de incidente, recuperación, prueba y responsables de guardia.

## Referencias

- [Technology Stack](../architecture/01-technology-stack.md)
- [Topología de plataforma](01-platform-topology.md)
- [ADR-002: Docker Compose](../architecture/adr/ADR-002-docker-compose-platform.md)
- [ADR-014: estrategia de desarrollo y pruebas cloud](../architecture/adr/ADR-014-cloud-development-and-testing-strategy.md)
- [ADR-016: estrategia Cloud First](../architecture/adr/ADR-016-cloud-first-strategy.md)
- [ADR-018: modelo fundacional mediante API](../architecture/adr/ADR-018-consilium-foundation-model-api.md)
- [Privacidad y protección de datos](../architecture/06-privacy-and-data-protection.md)