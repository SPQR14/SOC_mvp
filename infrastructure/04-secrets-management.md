# CASTRUM: Gestión de secretos

## Estado

```text
Diseño pendiente
```

## Decisiones vigentes

- Docker Secrets está aprobado para la etapa inicial.
- HashiCorp Vault permanece como evaluación futura para MSSP y producción avanzada.
- No se deben almacenar secretos, claves ni credenciales reales en el repositorio.
- Las credenciales de APIs de modelos y los conectores por tenant requieren controles de acceso, egreso, rotación y auditoría antes de producción.

La selección de un servicio administrado de secretos para AWS o GCP no está definida.

## Temas por definir

- Ciclo de vida, entrega, rotación, revocación y auditoría de secretos.
- Separación de secretos por entorno y tenant.
- Integración entre Docker Compose, el proveedor cloud elegido y los conectores.
- Procedimientos para incidentes y recuperación de credenciales.

## Referencias

- [Technology Stack](../architecture/01-technology-stack.md)
- [ADR-002: Docker Compose](../architecture/adr/ADR-002-docker-compose-platform.md)
- [ADR-014: estrategia de desarrollo y pruebas cloud](../architecture/adr/ADR-014-cloud-development-and-testing-strategy.md)
- [Privacidad y protección de datos](../architecture/06-privacy-and-data-protection.md)