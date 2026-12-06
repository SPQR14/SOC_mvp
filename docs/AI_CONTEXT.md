# AI Context — SPQR-INTELL

## Propósito

Este documento ofrece a asistentes de IA un punto de entrada para entender el proyecto y localizar sus fuentes normativas. Resume el contexto; no sustituye los documentos de arquitectura, blueprint ni ADR.

## Resumen del Proyecto

SPQR-INTELL es una plataforma de operaciones de seguridad diseñada para evolucionar hacia un servicio MSSP multi-tenant. La primera plataforma operada por SPQR-INTELL seguirá la estrategia **Cloud First**. AWS y GCP son alternativas en evaluación; el proveedor definitivo no está seleccionado. Se evalúa por separado ofrecer una modalidad on-premise a clientes con restricciones de nube; no está aprobada ni tiene arquitectura definida.

El repositorio contiene principalmente documentación de producto y arquitectura. La aprobación o descripción de una tecnología no demuestra que esté desplegada, probada o en producción.

## Fuentes de Verdad

Consulta la fuente correspondiente antes de proponer o realizar cambios:

| Tema | Fuente |
|---|---|
| Tecnologías, estado, versiones y roadmap | [Technology Stack](../architecture/01-technology-stack.md) |
| Nombres oficiales, responsabilidades y convenciones | [Platform Nomenclature](../architecture/10-platform-nomenclature.md) |
| Siglas y términos del proyecto | [Glosario SPQR-INTELL](glossary.md) |
| Comparación de modelos fundacionales | [Evaluación de modelos de IA](evaluations/foundation-models.md) |
| Comparación de proveedores cloud y cumplimiento | [Evaluación AWS vs GCP](evaluations/cloud-provider-comparison-and-lfpdppp.md) |
| Visión, objetivos, capacidades y contexto de producto | [Blueprint](../blueprint/) |
| Decisiones arquitectónicas aprobadas o pendientes | [ADRs](../architecture/adr/README.md) |
| Topología conceptual de CASTRUM | [Topología de plataforma](../infrastructure/01-platform-topology.md) |

Si hay diferencias entre un resumen y un ADR, verifica el estado del ADR y si existe una decisión posterior que lo sustituye. [ADR-016](../architecture/adr/ADR-016-cloud-first-strategy.md) establece Cloud First y reemplaza la estrategia histórica Local First de [ADR-001-SUP](../architecture/adr/ADR-001-SUP-local-first-strategy.md). [ADR-018](../architecture/adr/ADR-018-consilium-foundation-model-api.md) sustituye la estrategia de runtime local de [ADR-009-SUP](../architecture/adr/ADR-009-SUP-local-ai-with-ollama.md). Para nomenclatura, la fuente normativa es `architecture/10-platform-nomenclature.md`.

## Nomenclatura SPQR-INTELL

Los nombres romanos identifican capacidades arquitectónicas, no productos tecnológicos. En blueprints, la capacidad SPQR debe seguir como identidad principal; se permiten nombres de herramientas y detalles técnicos en secciones de implementación, con su estado claramente indicado.

| Capacidad | Responsabilidad | Implementación o estado documentado |
|---|---|---|
| **CASTRUM** | Infraestructura base | Ubuntu Server, Docker, Docker Compose, Traefik y Step-CA |
| **SPECULATOR** | Inteligencia de endpoints | Wazuh Agent |
| **VIGILES** | Detección y visibilidad de red | Suricata y Zeek |
| **PRAETORIUM** | Security Data Platform y SIEM | Wazuh, OpenSearch y Wazuh Dashboard como única interfaz del MVP; compatibilidad por validar antes de producción ([ADR-019](../architecture/adr/ADR-019-wazuh-dashboard-mvp-interface.md)); ClickHouse es futuro |
| **CENTURIO** | Motor e ingeniería de detección | Sigma, MITRE ATT&CK y reglas de detección |
| **TRIBUNUS** | Respuesta a incidentes | TheHive y Cortex |
| **LEGATUS** | Automatización y orquestación de respuesta | Shuffle |
| **CONSILIUM** | Inteligencia artificial multiagente | LangGraph y skills por agente; API de modelo fundacional, proveedor y modelo pendientes |
| **IMPERIUM** | Gobierno, controles y MSSP | Capacidad transversal; no representa por sí sola un producto o contenedor |

Agentes de CONSILIUM:

- **OPTIO:** triaje y priorización.
- **EXPLORATOR:** threat hunting e investigación de incidentes.
- **ARCHITECTUS:** ingeniería de detección y validación de calidad (QA).
- **SCRIBA:** reporting.
- **TABULARIUS:** recuperación de conocimiento y RAG.

Las anotaciones sobre opciones técnicas aún no aprobadas se mantienen como evaluaciones pendientes en [CONSILIUM, sección 22](../blueprint/08-ai-layer.md#22-evaluaciones-pendientes); no deben interpretarse como decisiones de tecnología.

Investigation no es un agente separado: corresponde a EXPLORATOR. QA no es un agente separado: corresponde a ARCHITECTUS.

## Decisiones y Límites Vigentes

- **Cloud First:** la primera implementación operativa de SPQR-INTELL será en la nube. El proveedor y los servicios gestionados siguen pendientes de selección. La portabilidad entre AWS y GCP es una meta, no una garantía de migración ni un plazo comprometido. La posible oferta on-premise para clientes con restricciones de nube es una evaluación independiente.
- **Contenedores:** Docker y Docker Compose forman parte de CASTRUM. Kubernetes, K3s y OpenShift están fuera del alcance inicial; K3s solo se reevaluará si hay necesidades operativas demostrables que Docker Compose no cubra.
- **Infraestructura como código:** Terraform está aprobado para gestionar infraestructura. Su aprobación no significa que los entornos, módulos o despliegues estén implementados; el proveedor cloud sigue pendiente.
- **CONSILIUM:** no se implementará Ollama. [ADR-018](../architecture/adr/ADR-018-consilium-foundation-model-api.md) establece el consumo de un modelo fundacional mediante API y skills portables por agente; proveedor, endpoint y modelo siguen pendientes. El modelo no tendrá acceso directo a las cuentas cloud de clientes: las consultas pasarán por conectores por tenant con permisos mínimos, y solo se enviará contexto autorizado y minimizado. Si el proveedor del modelo difiere de la nube del cliente, se debe aprobar explícitamente la transferencia de datos. Gemini 4 es candidato preferente a evaluar si se selecciona GCP, no una selección aprobada.
- **RAG:** requisito arquitectónico obligatorio para agentes que consulten conocimiento documental. La base vectorial y el modelo de embeddings siguen pendientes por ADR-012 y ADR-013; la Fase 1 de TABULARIUS no debe iniciar implementación operativa hasta cerrar esas decisiones, seleccionar la API de modelo y validar privacidad, aislamiento por tenant y trazabilidad.
- **Retención:** los periodos de 365 días para telemetría y un año desde el cierre para evidencia de casos son líneas base operativas, no mínimos legales universales. La política debe revisarse por tenant frente a la LFPDPPP y, cuando corresponda, GDPR u otras normas aplicables, además de la finalidad, contrato y retención legal.
- **PRAETORIUM:** Wazuh y OpenSearch son la base inicial. ClickHouse es una evolución analítica futura y no forma parte del MVP inicial.
- **SPECULATOR:** la implementación actual es Wazuh Agent. Un agente propio de kernel es una propuesta futura, no una decisión aprobada para el MVP.
- **VIGILES:** Suricata y Zeek son las tecnologías seleccionadas. La ruta recomendada para el MVP recolecta sus logs mediante Wazuh Agent en el sensor, Wazuh Manager y OpenSearch; debe validarse con una prueba de integración y no cambia la responsabilidad de detección de VIGILES.
- **Captura de red:** SPAN y TAP aplican a redes físicas cuando estén disponibles y autorizados; no son la topología predeterminada de producción cloud. AWS Traffic Mirroring y Google Cloud Packet Mirroring quedan como evaluaciones futuras, condicionadas a la selección del proveedor y a una prueba de cobertura.
- **Pipeline de telemetría:** Filebeat y Vector son candidatos futuros para recolección y procesamiento de logs; Metricbeat para métricas; Redpanda para buffering durable, replay o varios consumidores. Ninguno forma parte del MVP. Su evaluación debe justificarse con mediciones y evitar colectores redundantes.
- **MSSP:** el aislamiento por tenant, el control de acceso, la auditoría y la segregación de datos son objetivos de diseño; no asumir que ya están implementados.
- **CASTRUM:** los perfiles son capacidades agregadas de referencia, no capacidad garantizada de retención. El escenario de 50 GB/día por 365 días equivale a 18.25 TB brutos antes de réplicas, índices, crecimiento y respaldos; los costos y disponibilidad por región siguen pendientes de cotizar y validar. Ver la [evaluación cloud](evaluations/cloud-provider-comparison-and-lfpdppp.md). Los objetivos RPO/RTO son referencias que deben validarse; la cantidad final de hosts no está fijada.

## Reglas para Asistentes de IA

1. Revisa las fuentes de verdad relevantes antes de responder o editar.
2. Consulta [el glosario](glossary.md) para interpretar siglas y términos del proyecto; conserva sus definiciones contextualizadas.
3. Usa la nomenclatura SPQR-INTELL como identidad funcional y nombra las herramientas como implementaciones.
4. Distingue claramente entre aprobado, pendiente, futuro, propuesto y desplegado/validado.
5. No conviertas una propuesta de blueprint en una decisión aprobada si no está respaldada por un ADR vigente.
6. No inventes tecnologías, proveedores, dominios, topologías de captura ni detalles de configuración.
7. Conserva los ADR existentes salvo que el usuario solicite expresamente modificarlos.
8. Si las fuentes se contradicen o falta una decisión necesaria, señala la discrepancia antes de asumir una solución.
9. Mantén los cambios acotados, actualiza la documentación directamente relacionada y valida enlaces, tablas y diagramas afectados.
10. Cuando encuentres una herramienta mencionada que no esté aprobada, regístrala en Technology Stack como evaluación futura con descripción, beneficio potencial y etapa ideal; no la presentes como parte del MVP ni como decisión aprobada.

## Mantenimiento

Actualiza este resumen cuando cambien decisiones arquitectónicas, estados tecnológicos o asignaciones de nomenclatura. Mantén el detalle y la justificación en la fuente especializada correspondiente; evita duplicar aquí el contenido completo de otros documentos.
