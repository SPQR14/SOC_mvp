# CASTRUM: Almacenamiento

## Estado

```text
Requisitos y ciclo de vida documentados; clases y dimensionamiento final pendientes
```

## Alcance

Definir los requisitos de persistencia, capacidad, rendimiento, retención y durabilidad para PRAETORIUM, TRIBUNUS, configuración y datos de soporte. La selección de proveedor cloud, las clases de almacenamiento y los perfiles finales de capacidad siguen pendientes.

## Inventario lógico de datos

| Datos | Componentes | Requisito de persistencia |
|---|---|---|
| Telemetría, alertas e índices retenidos | PRAETORIUM: OpenSearch y datos operativos necesarios de Wazuh | Persistencia independiente del ciclo de vida del contenedor. Capacidad y retención según el tier y la política aprobada para cada tenant. |
| Casos, comentarios, artefactos y evidencia | TRIBUNUS: TheHive y datos requeridos por Cortex | Persistencia y protección acordes con la criticidad del caso; conservar según la política del tenant y las retenciones legales documentadas. |
| Base de datos y material criptográfico privado | CASTRUM: Step-CA | Activos críticos con acceso restringido; proteger y respaldar por separado conforme a la política de secretos y recuperación. |
| Configuración operativa | CASTRUM y servicios de SPQR-INTELL | Mantener versiones aprobadas en control de versiones; persistir datos locales que no puedan reconstruirse desde el repositorio. |
| Reglas y workflows | CENTURIO y LEGATUS | Preferir artefactos versionados en el repositorio correspondiente; identificar dependencias que deban restaurarse para recuperar la operación. |
| Estado, conocimiento y memoria de CONSILIUM | LangGraph y RAG | Persistencia, tecnología vectorial, embeddings y retención pendientes. No asumir un motor o servicio desplegado. |
| Cachés y resultados intermedios | Servicios que los generen | Tratar como temporales solo si se pueden regenerar sin perder la única copia de eventos, casos o evidencia. |

ClickHouse está en roadmap y no forma parte del MVP inicial. La tecnología de persistencia para RAG y memoria de CONSILIUM continúa pendiente.

## Retención y ciclo de vida

La línea base operativa de telemetría es de **365 días totales desde la ingesta**:

| Tier conceptual | Días desde la ingesta | Volumen bruto de referencia a 50 GB/día |
|---|---:|---:|
| Hot / online | 1–90 | 4.50 TB |
| Warm | 91–180 | 4.50 TB |
| Archive | 181–365 | 9.25 TB |
| **Total** | **365** | **18.25 TB** |

Los tiers son partes de un solo ciclo, no periodos que se suman. Los casos y la evidencia asociada tienen como referencia al menos un año después del cierre. Estas líneas base no son mínimos legales universales: la política efectiva debe definirse por tenant y finalidad, considerando la LFPDPPP y, cuando corresponda, GDPR u otras normas aplicables, contratos, solicitudes y retenciones legales.

La eliminación o anonimización al vencer el plazo debe ser controlada y verificable. El ciclo de vida debe considerar las copias de respaldo y sus ventanas de retención; no se debe asumir que borrar el dato activo elimina de inmediato todas sus copias.

## Referencia de dimensionamiento

El escenario de 50 GB/día durante 365 días equivale a 18.25 TB de telemetría bruta en unidades decimales. No incluye expansión física de índices, réplicas, reserva operativa, crecimiento, evidencia de casos ni respaldos; por lo tanto, no representa capacidad de disco requerida.

Dimensionar cada tier con mediciones de ingesta y pruebas representativas. Para OpenSearch, incluir el factor físico medido del índice, número de réplicas, crecimiento, capacidad reservada para mantenimiento y recuperación, rendimiento de disco y patrón de consultas. Calcular el destino de respaldo aparte según frecuencia, retención y objetivos de recuperación.

La estimación preliminar de 5 TB para OpenSearch no está aprobada: no se precisó si era por nodo o por clúster ni su relación con réplicas, reserva o crecimiento. Ver la [reconciliación de perfiles CASTRUM y escenario cloud](../docs/evaluations/cloud-provider-comparison-and-lfpdppp.md).

## Requisitos de almacenamiento

- Mantener los datos persistentes fuera del ciclo de vida del contenedor y separar datos activos, temporales y respaldos.
- Definir para cada volumen su propietario, componente, clasificación, tenant o alcance global, ubicación, capacidad, rendimiento, cifrado, política de retención y procedimiento de eliminación.
- Aplicar cifrado en tránsito y en reposo con administración de llaves aprobada; la tecnología y el servicio cloud están pendientes.
- Restringir acceso a volúmenes y snapshots a identidades de servicio y operadores autorizados. No usar la red como único control de acceso.
- Preservar el aislamiento entre tenants en permisos, índices o colecciones y procesos de exportación, restauración y eliminación.
- Monitorear capacidad, crecimiento, latencia, errores de lectura/escritura y fallas de movimiento entre tiers; alertar antes de la saturación.
- Probar la integridad y restauración de los datos críticos. La política de copias se documenta en [Respaldos y recuperación](05-backup-and-restore.md).

## Temas por definir

- Selección de AWS o GCP, región, clases/servicios administrados, volumen, rendimiento y redundancia.
- Factor físico de índice y réplicas medidos con la carga y configuración previstas.
- Crecimiento, picos de ingesta, concurrencia de consultas y reserva operativa por perfil de CASTRUM.
- Política por tenant para datos de casos, evidencias, telemetría, auditoría y datos de CONSILIUM.
- Cifrado, administración de llaves, replicación entre zonas o regiones y costos asociados.
- Implementación de tiers, recuperación desde archive, latencia y costos de egreso o restauración.
- Retención y eliminación de copias de respaldo, y evidencia verificable de eliminación o anonimización.
- Objetivos RPO/RTO por servicio y resultados de pruebas de restauración.

## Referencias

- [Technology Stack](../architecture/01-technology-stack.md)
- [Privacidad y protección de datos](../architecture/06-privacy-and-data-protection.md)
- [Respaldos y recuperación](05-backup-and-restore.md)
- [Topología de plataforma](01-platform-topology.md)
- [Evaluación de proveedores cloud](../docs/evaluations/cloud-provider-comparison-and-lfpdppp.md)