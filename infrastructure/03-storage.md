# CASTRUM: Almacenamiento

## Estado

```text
Diseño pendiente
```

## Alcance

Definir persistencia, capacidad, rendimiento, retención y durabilidad para PRAETORIUM, TRIBUNUS, configuración y datos de soporte. La selección de proveedor cloud y los perfiles finales de capacidad siguen pendientes.

## Requisitos documentados

- La línea base de telemetría de seguridad es de 365 días totales desde la ingesta: días 1–90 hot/online, 91–180 warm y 181–365 archive.
- Los casos y la evidencia asociada se conservan al menos un año después del cierre; contratos o retenciones legales documentadas pueden extender el periodo.
- Los volúmenes por nivel deben calcularse como partes de un ciclo total de 365 días, no como periodos que se suman.
- Los plazos anteriores son líneas base, no mínimos legales universales. La configuración debe permitir aplicar la política de retención aprobada para cada tenant y jurisdicción, incluida la LFPDPPP y, cuando corresponda, GDPR u otras normas similares.
- OpenSearch, Wazuh y TheHive contienen datos que requieren persistencia y controles de protección.
- ClickHouse está en roadmap y no forma parte del MVP inicial.

## Temas por definir

- Tipos y tamaños de volúmenes, clases de almacenamiento y crecimiento esperado.
- Cifrado, administración de llaves, replicación y disponibilidad.
- Separación de datos por tenant y ciclo de vida de los datos.
- Eliminación o anonimización controlada y evidencia de cumplimiento al vencer la retención aprobada.
- Costos de los niveles hot, warm y archive, y relación con los respaldos.
- Objetivos RPO/RTO y pruebas de restauración.

## Referencias

- [Technology Stack](../architecture/01-technology-stack.md)
- [Privacidad y protección de datos](../architecture/06-privacy-and-data-protection.md)
- [Respaldos y recuperación](05-backup-and-restore.md)