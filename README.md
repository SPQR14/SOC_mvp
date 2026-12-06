# SPQR-INTELL

Repositorio de documentación para diseñar una plataforma SOC con evolución hacia un servicio MSSP multi-tenant. Los documentos describen decisiones, propuestas y objetivos; por sí solos no demuestran que una capacidad esté implementada o en producción.

## Inicio rápido

- [Visión de la plataforma](blueprint/01-vision-and-architecture.md)
- [Technology Stack](architecture/01-technology-stack.md)
- [Registro de decisiones arquitectónicas](architecture/05-architecture-decisions-log.md) y [carpeta de ADR](architecture/adr/README.md)
- [Topología de CASTRUM](infrastructure/01-platform-topology.md)
- [Contexto para asistentes de IA](docs/AI_CONTEXT.md)

## Estado vigente

- **Cloud First:** AWS y GCP están en evaluación; el proveedor cloud de SPQR-INTELL no está seleccionado.
- **Modalidad on-premise:** se evalúa ofrecer a futuro una instalación para clientes con restricciones de uso de la nube. No está aprobada y no cambia el despliegue Cloud First inicial.
- **Infraestructura como código:** Terraform está aprobado, pero este repositorio aún no contiene módulos ni despliegues de Terraform.
- **CONSILIUM:** está aprobada la estrategia de consumir un modelo fundacional por API; proveedor, endpoint y modelo están pendientes.
- **RAG:** es obligatorio para los agentes que consultan conocimiento documental; la base vectorial y los embeddings siguen pendientes.
- **Implementación:** el repositorio está enfocado en documentación. La aprobación de una tecnología no significa que ya esté desplegada o validada.

Consulta las fuentes normativas antes de proponer cambios:

- [Technology Stack](architecture/01-technology-stack.md): tecnologías, estados y roadmap.
- [ADR vigentes y pendientes](architecture/05-architecture-decisions-log.md): contexto y estado de decisiones.
- [Blueprint](blueprint/): visión, capacidades y diseño por capa.
- [Documentación de infraestructura](infrastructure/README.md): topología, redes, almacenamiento, secretos y respaldos.
- [Evaluaciones](docs/evaluations/): comparación de proveedores cloud y modelos de IA.
- [Glosario](docs/glossary.md) y [referencias legales](docs/references/legal/README.md).

## Estructura

| Carpeta | Contenido |
|---|---|
| `architecture/` | Stack, decisiones y referencias de arquitectura. |
| `blueprint/` | Visión y diseño funcional por capas SPQR-INTELL. |
| `infrastructure/` | Documentación de topología y operación de CASTRUM; no son archivos de despliegue. |
| `docs/` | Contexto, glosario, evaluaciones y referencias. |
| `proposals/` | Propuestas futuras aún no aprobadas. |
| `archive/` | Material histórico que no es fuente normativa vigente. |

## Criterio de lectura

Verifica el estado en la fuente especializada. Distingue entre **aprobado**, **pendiente**, **evaluación futura**, **propuesto** e **implementado/validado**; no infieras implementación a partir de una decisión aprobada.
