# AI Context — SPQR-INTELL

## Propósito

Este documento ofrece a asistentes de IA un punto de entrada para entender el proyecto y localizar sus fuentes normativas. Resume el contexto; no sustituye los documentos de arquitectura, blueprint ni ADR.

## Resumen del Proyecto

SPQR-INTELL es una plataforma de operaciones de seguridad diseñada para evolucionar hacia un servicio MSSP multi-tenant. La estrategia vigente es **Cloud First**. AWS y GCP son alternativas en evaluación; el proveedor definitivo no está seleccionado.

El repositorio contiene principalmente documentación de producto y arquitectura. La aprobación o descripción de una tecnología no demuestra que esté desplegada, probada o en producción.

## Fuentes de Verdad

Consulta la fuente correspondiente antes de proponer o realizar cambios:

| Tema | Fuente |
|---|---|
| Tecnologías, estado, versiones y roadmap | [Technology Stack](../architecture/01-technology-stack.md) |
| Nombres oficiales, responsabilidades y convenciones | [Platform Nomenclature](../architecture/10-platform-nomenclature.md) |
| Visión, objetivos, capacidades y contexto de producto | [Blueprint](../blueprint/) |
| Decisiones arquitectónicas aprobadas o pendientes | [ADRs](../architecture/) |
| Topología conceptual de CASTRUM | [Platform Topology](../docker/01-platform-topology.md) |

Si hay diferencias entre un resumen y un ADR, verifica el estado del ADR y si existe una decisión posterior que lo sustituye. El ADR-016 establece Cloud First y reemplaza la estrategia histórica Local First del ADR-001. Para nomenclatura, la fuente normativa es `architecture/10-platform-nomenclature.md`.

## Nomenclatura SPQR-INTELL

Los nombres romanos identifican capacidades arquitectónicas, no productos tecnológicos.

| Capacidad | Responsabilidad | Implementación o estado documentado |
|---|---|---|
| **CASTRUM** | Infraestructura base | Ubuntu Server, Docker, Docker Compose, Traefik y Step-CA |
| **SPECULATOR** | Inteligencia de endpoints | Wazuh Agent |
| **VIGILES** | Detección y visibilidad de red | Suricata y Zeek |
| **PRAETORIUM** | Security Data Platform y SIEM | Wazuh, OpenSearch y OpenSearch Dashboards; ClickHouse es futuro |
| **CENTURIO** | Motor e ingeniería de detección | Sigma, MITRE ATT&CK y reglas de detección |
| **TRIBUNUS** | Respuesta a incidentes | TheHive y Cortex |
| **LEGATUS** | Automatización y orquestación de respuesta | Shuffle |
| **CONSILIUM** | Inteligencia artificial multiagente | Ollama, Qwen, Llama y LangGraph |
| **IMPERIUM** | Gobierno, controles y MSSP | Capacidad transversal; no representa por sí sola un producto o contenedor |

Agentes de CONSILIUM:

- **OPTIO:** triaje y priorización.
- **EXPLORATOR:** threat hunting e investigación de incidentes.
- **ARCHITECTUS:** ingeniería de detección y validación de calidad (QA).
- **SCRIBA:** reporting.
- **TABULARIUS:** recuperación de conocimiento y RAG.

Investigation no es un agente separado: corresponde a EXPLORATOR. QA no es un agente separado: corresponde a ARCHITECTUS.

## Decisiones y Límites Vigentes

- **Cloud First:** la primera implementación operativa será en la nube. El proveedor y los servicios gestionados siguen pendientes de selección.
- **Contenedores:** Docker y Docker Compose forman parte de CASTRUM. Kubernetes, K3s y OpenShift están fuera del alcance inicial.
- **Infraestructura como código:** Terraform está aprobado para gestionar infraestructura. Su aprobación no significa que los entornos, módulos o despliegues estén implementados; el proveedor cloud sigue pendiente.
- **PRAETORIUM:** Wazuh y OpenSearch son la base inicial. ClickHouse es una evolución analítica futura y no forma parte del MVP inicial.
- **SPECULATOR:** la implementación actual es Wazuh Agent. Un agente propio de kernel es una propuesta futura, no una decisión aprobada para el MVP.
- **VIGILES:** Suricata y Zeek son las tecnologías seleccionadas. La ubicación de los sensores y el método de captura dependen del entorno y aún requieren diseño.
- **Pipeline de telemetría:** Vector es candidato de evaluación futura para procesar y enrutar eventos de VIGILES. Redpanda es candidato futuro si las mediciones justifican buffering durable, replay o varios consumidores. Ninguno forma parte del stack aprobado o del MVP.
- **CONSILIUM:** Ollama es el runtime autogestionado documentado. RAG es un requisito arquitectónico; la base vectorial y el modelo de embeddings siguen pendientes de decisión.
- **MSSP:** el aislamiento por tenant, el control de acceso, la auditoría y la segregación de datos son objetivos de diseño; no asumir que ya están implementados.
- **CASTRUM:** los perfiles de capacidad y objetivos de recuperación son referencias que deben validarse. La cantidad final de hosts no está fijada.

## Reglas para Asistentes de IA

1. Revisa las fuentes de verdad relevantes antes de responder o editar.
2. Usa la nomenclatura SPQR-INTELL como identidad funcional y nombra las herramientas como implementaciones.
3. Distingue claramente entre aprobado, pendiente, futuro, propuesto y desplegado/validado.
4. No conviertas una propuesta de blueprint en una decisión aprobada si no está respaldada por un ADR vigente.
5. No inventes tecnologías, proveedores, dominios, topologías de captura ni detalles de configuración.
6. Conserva los ADR existentes salvo que el usuario solicite expresamente modificarlos.
7. Si las fuentes se contradicen o falta una decisión necesaria, señala la discrepancia antes de asumir una solución.
8. Mantén los cambios acotados, actualiza la documentación directamente relacionada y valida enlaces, tablas y diagramas afectados.

## Mantenimiento

Actualiza este resumen cuando cambien decisiones arquitectónicas, estados tecnológicos o asignaciones de nomenclatura. Mantén el detalle y la justificación en la fuente especializada correspondiente; evita duplicar aquí el contenido completo de otros documentos.
