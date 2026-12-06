# CASTRUM: Redes y conectividad

## Estado

```text
Diseño de referencia; implementación por proveedor pendiente
```

## Alcance

Definir los requisitos de segmentación y comunicación de CASTRUM, sus fuentes de telemetría y los conectores por tenant. Este documento establece límites y flujos lógicos; no es una configuración ejecutable y no aprueba una topología específica de AWS o GCP. La primera implementación operativa será Cloud First; la posible modalidad on-premise para clientes con restricciones de nube está en evaluación y no tiene topología aprobada.

## Decisiones y límites vigentes

- La plataforma operativa será Cloud First; AWS y GCP siguen en evaluación según [ADR-016](../architecture/adr/ADR-016-cloud-first-strategy.md).
- Las redes lógicas de referencia son `soc-external`, `soc-management`, `soc-apps` y `soc-data`, según la [topología de CASTRUM](01-platform-topology.md).
- Traefik es el punto de entrada para los servicios publicados. OpenSearch, Wazuh Manager, bases de datos y servicios internos no se exponen directamente.
- La administración de la plataforma se restringe a operadores autorizados y no comparte el acceso destinado a usuarios o clientes.
- SPECULATOR y VIGILES son fuentes independientes que envían telemetría a PRAETORIUM. El mecanismo para que VIGILES observe tráfico cloud depende del proveedor y debe validarse antes de aceptar su cobertura.
- CONSILIUM accede a entornos de clientes mediante conectores por tenant con permisos mínimos. El modelo no recibe credenciales ni se conecta directamente a las cuentas.
- No se han definido puertos, CIDR, subredes, zonas, rutas, VPN, peering ni servicios administrados. No deben inferirse del diagrama conceptual.

## Segmentación lógica

| Red lógica | Uso | Límite de exposición |
|---|---|---|
| `soc-external` | Entrada de operadores y usuarios a los servicios publicados. | Termina en Traefik; no proporciona acceso directo a servicios de datos o administración. |
| `soc-management` | Administración del host y de los servicios. | Solo operadores autorizados; no es una red de acceso para clientes. El método concreto de acceso queda pendiente. |
| `soc-apps` | Integración entre servicios de aplicación de SPQR-INTELL. | Permite solo las comunicaciones requeridas entre capas; no implica confianza automática entre servicios. |
| `soc-data` | Acceso a OpenSearch y a los componentes de datos que lo requieran. | Restringida a identidades y servicios autorizados; no se publica hacia Internet. |

Estos nombres describen zonas lógicas y no requieren una correspondencia uno a uno con subredes cloud. La traducción a VPC/VNet, subredes, grupos de seguridad, firewalls y políticas de rutas se hará cuando se seleccione proveedor y topología.

## Relación entre dominios cloud y redes de contenedores

El blueprint de CASTRUM distingue los dominios funcionales de segmentación dentro de la red virtual cloud de las redes Docker `soc-*`. Son niveles distintos y la correspondencia siguiente es conceptual, no una asignación de subredes ni una configuración de runtime:

| Dominio funcional del blueprint | Red Docker relacionada | Relación |
|---|---|---|
| Management Network | `soc-management` | Agrupa el propósito administrativo; el acceso y sus límites deben mantenerse restringidos en ambos niveles. |
| Application Network | `soc-apps` | Aloja las comunicaciones requeridas entre servicios de aplicación, sujetas a identidad y autorización. |
| Data Network | `soc-data` | Restringe el acceso a OpenSearch y otros componentes de datos. |
| Monitoring Network | Sin red Docker dedicada definida | Describe los flujos de telemetría, no una red adicional aprobada. El ingreso de Wazuh Agent y los eventos de VIGILES debe encaminarse por una ruta protegida aún por definir, sin asumir exposición directa de Wazuh Manager. |
| Entrada de usuarios y servicios publicados | `soc-external` | Es la red Docker de entrada hacia Traefik; no representa por sí sola una subred cloud ni habilita acceso directo a servicios internos. |

## Flujos de referencia

| Origen | Destino | Requisito |
|---|---|---|
| Operadores y usuarios autorizados | Traefik | Publicar solo las interfaces aprobadas y proteger el acceso con TLS y autenticación. |
| Traefik | Wazuh Dashboard, TheHive y Shuffle, según autorización | Enrutar a los servicios aprobados; no publicar sus puertos de datos o administración. |
| Endpoints con Wazuh Agent | PRAETORIUM / Wazuh | Permitir únicamente el flujo de ingesta requerido por la configuración aprobada de Wazuh. Los puertos concretos quedan pendientes. |
| Sensores de VIGILES | PRAETORIUM | Transportar los eventos de Suricata y Zeek por un canal definido y protegido; validar volumen, pérdida y continuidad. |
| Servicios de aplicación | PRAETORIUM / OpenSearch | Acceso desde las identidades y servicios que lo requieran, con autorización además de segmentación de red. |
| CONSILIUM | API del modelo fundacional | Egreso controlado al proveedor aprobado; minimizar los datos enviados y no exponer credenciales al modelo. El proveedor sigue pendiente según ADR-018. |
| Conector por tenant | Cuenta o proyecto cloud del cliente | Consultar solo fuentes autorizadas con identidad y permisos mínimos. Mecanismo de identidad, rutas y ubicación quedan pendientes por proveedor y tenant. |
| Administradores autorizados | Plano de administración | Acceso restringido y auditable. No habilitar administración pública directa como valor predeterminado. |

Los flujos son requisitos conceptuales, no reglas de firewall listas para desplegar. Toda comunicación no documentada debe permanecer deshabilitada hasta que se justifique y apruebe.

## Controles de diseño

- Aplicar mínimo privilegio a las rutas de red y a las identidades de servicio; la segmentación no sustituye autenticación ni autorización.
- Evitar exposición pública de OpenSearch, Wazuh Manager, bases de datos, interfaces administrativas y almacenamiento.
- Limitar el egreso a dependencias aprobadas, incluidas actualizaciones, APIs externas y servicios de identidad; registrar el propósito y responsable de cada excepción.
- Proteger con TLS las conexiones publicadas y las comunicaciones internas que lo requieran. La política de certificados se define en la [topología](01-platform-topology.md).
- Mantener DNS de servicios en un espacio privado controlado y evitar que los nombres internos revelen información sensible.
- Para cada tenant, documentar fuentes autorizadas, identidad del conector, permisos, destinos, límites de consulta y registro de actividad. No compartir credenciales entre tenants.
- Validar que la captura de VIGILES cubra el tráfico esperado; SPAN/TAP, Traffic Mirroring y Packet Mirroring no se consideran mecanismos elegidos por este documento.

## Pendiente antes del despliegue cloud

- Seleccionar AWS o GCP, región y modelo de cuentas/proyectos y entornos.
- Definir VPC/VNet, subredes, zonas, CIDR, rutas, controles de entrada/salida y acceso administrativo.
- Aprobar la matriz de puertos y protocolos por servicio y confirmar la compatibilidad con los agentes y sensores.
- Definir el punto de ingreso, el sentido de conexión, la autenticación y la ubicación de red para Wazuh Agent y los eventos de VIGILES; no exponer Wazuh Manager directamente a Internet.
- Elegir conectividad con clientes y mecanismo de identidad de los conectores por tenant.
- Validar el método de captura y cobertura de VIGILES en los entornos objetivo.
- Definir DNS, emisión y renovación de certificados, monitoreo de red, alertas y evidencia de auditoría.
- Probar segmentación, egreso, exposición y aislamiento por tenant antes de producción.

## Pendiente para una eventual modalidad on-premise

Esta modalidad para clientes con restricciones de nube está en evaluación y no forma parte del despliegue inicial Cloud First. Antes de ofrecerla, definir la infraestructura soportada, los límites de red entre SPQR-INTELL y la red del cliente, conectividad para soporte y actualizaciones, rutas de telemetría, captura de VIGILES, acceso administrativo, aislamiento de tenants y responsabilidades operativas. No asumir que la segmentación cloud puede trasladarse sin cambios.

## Referencias

- [Topología de plataforma](01-platform-topology.md)
- [Blueprint de fundamento de plataforma](../blueprint/02-platform-foundation.md)
- [Arquitectura de referencia](../architecture/04-reference-architecture.md)
- [Privacidad y protección de datos](../architecture/06-privacy-and-data-protection.md)
- [Comparación de proveedores cloud](../docs/evaluations/cloud-provider-comparison-and-lfpdppp.md)
- [ADR-016: estrategia Cloud First](../architecture/adr/ADR-016-cloud-first-strategy.md)
- [ADR-018: modelo fundacional mediante API](../architecture/adr/ADR-018-consilium-foundation-model-api.md)