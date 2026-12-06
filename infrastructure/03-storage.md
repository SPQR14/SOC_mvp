# CASTRUM: Almacenamiento

## Estado

```text
Diseño pendiente
```

## Alcance

Definir persistencia, capacidad, rendimiento, retención y durabilidad para PRAETORIUM, TRIBUNUS, configuración y datos de soporte. La selección de proveedor cloud y los perfiles finales de capacidad siguen pendientes.

## Requisitos documentados

- La documentación de privacidad establece 90 días online para logs SOC y un año mínimo para casos. Estos periodos deben reflejarse en el diseño de almacenamiento y retención.
- OpenSearch, Wazuh y TheHive contienen datos que requieren persistencia y controles de protección.
- ClickHouse está en roadmap y no forma parte del MVP inicial.

## Temas por definir

- Tipos y tamaños de volúmenes, clases de almacenamiento y crecimiento esperado.
- Cifrado, administración de llaves, replicación y disponibilidad.
- Separación de datos por tenant y ciclo de vida de los datos.
- Relación entre almacenamiento principal, archivo y respaldos.
- Objetivos RPO/RTO y pruebas de restauración.

## Referencias

- [Technology Stack](../architecture/01-technology-stack.md)
- [Privacidad y protección de datos](../architecture/06-privacy-and-data-protection.md)
- [Respaldos y recuperación](05-backup-and-restore.md)