# Technology Stack

> Inventario oficial de tecnologías aprobadas para la plataforma SOC.
>
> Este documento actúa como referencia central para las herramientas, plataformas, frameworks y dependencias tecnológicas utilizadas por el proyecto.
>
> El objetivo es mantener una visión consolidada del stack tecnológico actual, facilitar futuras revisiones y documentar la justificación de las decisiones adoptadas.

---

## 1. Objetivo

### Propósito

Definir el stack tecnológico oficial de SPQR-INTELL, la plataforma SOC.

Este documento responde a las siguientes preguntas:

- ¿Qué herramientas forman parte de la plataforma?
- ¿Qué función cumple cada una?
- ¿Cuál es su estado dentro del proyecto?
- ¿Cuáles son las dependencias críticas?
- ¿Qué alternativas fueron consideradas?

### Alcance

Incluye:

- Infraestructura
- Implementación cloud sobre AWS y GCP
- SIEM
- Network Detection
- Detection Engineering
- Incident Response
- SOAR
- Artificial Intelligence
- Gestión documental
- Automatización
- Seguridad de plataforma

No incluye:

- Servicios propietarios de AWS o GCP como dependencias centrales
- Herramientas experimentales
- Tecnologías descartadas

La selección del proveedor cloud y de sus servicios gestionados queda pendiente de evaluación.

---

## 2. Principios de Selección Tecnológica

Toda tecnología seleccionada deberá cumplir la mayor cantidad posible de los siguientes criterios:

### Open Source Preferente

La prioridad será utilizar herramientas Open Source maduras.

### Cloud Agnostic

La arquitectura debe poder desplegarse en AWS y GCP, evitando dependencias exclusivas de un solo proveedor.

### Container Friendly

Debe ser compatible con:

- Docker
- Docker Compose

### Comunidad Activa

Debe existir:

- Comunidad técnica activa
- Desarrollo continuado
- Documentación adecuada

### Escalabilidad

Debe permitir la evolución futura hacia:

```text
SOC
↓
MSSP
↓
Plataforma SaaS
```

### Automatización

Debe exponer:

- API
- CLI
- Integraciones

---

## 3. Arquitectura SPQR-INTELL

SPQR-INTELL utiliza una nomenclatura arquitectónica inspirada en la organización militar romana. Los nombres representan capacidades de la plataforma y no herramientas específicas; las implementaciones pueden evolucionar sin cambiar la identidad funcional de cada capa.

| Capa SPQR | Capacidad Arquitectónica | Implementación Actual |
|---|---|---|
| CASTRUM | Infraestructura base y servicios de plataforma. | Ubuntu Server, Docker, Docker Compose, Traefik y Step-CA. |
| SPECULATOR | Telemetría y monitoreo de endpoints. | Wazuh Agent. |
| PRAETORIUM | Security Data Platform: ingesta, correlación, indexación, búsqueda, hunting y retención de datos. | Wazuh, OpenSearch y OpenSearch Dashboards; ClickHouse en roadmap. |
| VIGILES | Detección y visibilidad de red. | Suricata y Zeek. |
| CENTURIO | Motor de detección: reglas, correlación, ATT&CK mapping y casos de uso. | Sigma, reglas de Wazuh, reglas de Suricata y MITRE ATT&CK; YARA a futuro. |
| TRIBUNUS | Gestión de casos, evidencias, IOC e investigaciones de incidentes. | TheHive y Cortex. |
| LEGATUS | Automatización, orquestación e integraciones de respuesta. | Shuffle. |
| CONSILIUM | Inteligencia artificial, triage, hunting, reporting y consulta de conocimiento. | Ollama, Qwen, Llama y LangGraph; RAG a futuro. |
| IMPERIUM | Gobierno, RBAC, cumplimiento, multi-tenancy, SLAs y auditoría. | Governance & MSSP Controls. |

---

## 4. Sistemas Operativos

### Plataforma Base

#### Ubuntu Server LTS

Estado:

```text
Aprobado
```

##### Funciones

- Instancia principal de cómputo cloud
- Sensores NDR
- Servicios auxiliares

##### Motivos de Selección

- Amplia adopción empresarial
- Excelente soporte Docker
- Comunidad madura
- Ciclos LTS predecibles

##### Riesgos

- Requiere conocimientos Linux
- Dependencia de mantenimiento propio

### Virtualización y Contenedores

#### Docker

Estado:

```text
Aprobado
```

##### Funciones

- Empaquetado de servicios
- Despliegue reproducible
- Aislamiento

##### Uso Previsto

Todos los componentes del SOC.

#### Docker Compose

Estado:

```text
Aprobado
```

##### Funciones

- Orquestación básica
- Gestión de redes
- Gestión de volúmenes

##### Observación

Kubernetes queda fuera del alcance inicial.

#### K3s

Estado:

```text
Evaluación Futura
```

#### Kubernetes

Estado:

```text
Evaluación Futura
```

---

## 5. Endpoint Intelligence (SPECULATOR)

SPECULATOR representa la capacidad de monitoreo y recolección de telemetría de los endpoints.

### Estado

```text
Aprobado
```

### Implementación Actual

- Wazuh Agent

### Implementaciones Futuras

- Sysmon
- Velociraptor

### Funciones

- Telemetría de procesos
- Telemetría de red
- Inventario
- Integridad de archivos

### Rol Arquitectónico

Corresponde a:

```text
SPECULATOR
```

### Otras Herramientas de Endpoint en Evaluación

#### FleetDM

Fleet Management

Estado:

```text
Evaluación Futura
```

#### osquery

Endpoint Telemetry

Estado:

```text
Evaluación Futura
```

#### Velociraptor

DFIR y Enterprise Hunting.

Estado:

```text
Evaluación Futura
```

---

## 6. SIEM (PRAETORIUM)

PRAETORIUM representa la Security Data Platform de SPQR-INTELL.

Responsabilidades:

- Collection
- Correlation
- Search
- Dashboards
- Analytics
- Historical Storage

### Wazuh

Estado:

```text
Aprobado
```

#### Funciones

- Log Collection
- File Integrity Monitoring (FIM)
- Vulnerability Detection
- Compliance Monitoring
- Alerting

#### Casos de Uso

- Windows Monitoring
- Linux Monitoring
- Security Events
- Compliance

#### Ventajas

- Open Source
- Amplia adopción
- Integración OpenSearch

#### Riesgos

- Curva de aprendizaje
- Requiere tuning continuo

### OpenSearch

Estado:

```text
Aprobado
```

#### Funciones

- Almacenamiento de logs
- Búsquedas
- Indexación
- Dashboards
- Hunting

#### Ventajas

- Escalable
- Open Source
- API potente

#### Riesgos

- Consumo elevado de RAM
- Crecimiento continuo de almacenamiento

### OpenSearch Dashboards

Estado:

```text
Aprobado
```

#### Funciones

- Visualización
- Exploración de eventos
- Dashboards

### ClickHouse

Estado:

```text
Evaluación Avanzada
```

#### Funciones

- Analytics
- Data Warehouse
- Reporting
- Long-Term Storage
- MSSP Metrics
- MSSP Reporting
- Historical Analysis

#### Rol Arquitectónico

Forma parte de PRAETORIUM como capa analítica.

#### Estado Arquitectónico

No forma parte del MVP inicial.

Se considera una evolución futura de PRAETORIUM y un componente estratégico para futuras versiones.

---

## 7. Network Detection (VIGILES)

VIGILES corresponde a la capa de detección de red.

La ruta de transporte de los logs de Suricata y Zeek hacia PRAETORIUM sigue pendiente de diseño y validación. Filebeat y Metricbeat aparecen como componentes propuestos en el blueprint de VIGILES, pero no están aprobados en este stack. Vector se mantiene como candidato para evaluación futura; no se asume como parte de la implementación actual ni como sustituto ya seleccionado.

### Suricata

Estado:

```text
Aprobado
```

#### Funciones

- IDS
- IPS (futuro)
- IOC Matching
- Network Detection

#### Integraciones

- OpenSearch
- Wazuh

#### Ventajas

- Alto rendimiento
- Comunidad madura

### Zeek

Estado:

```text
Aprobado
```

#### Funciones

- Metadata Collection
- DNS Analysis
- TLS Analysis
- Threat Hunting

#### Ventajas

- Excelente visibilidad
- Contexto de investigación

#### Relación con Suricata

```text
Suricata = Detección
Zeek = Contexto
```

---

## 8. Incident Response (TRIBUNUS)

### TheHive

Estado:

```text
Aprobado
```

#### Funciones

- Gestión de casos
- Gestión de incidentes
- Evidencias

#### Ventajas

- Estándar Open Source de referencia para IR

### Cortex

Estado:

```text
Aprobado
```

#### Funciones

- Enrichment
- IOC Analysis
- Integración de inteligencia

#### Integraciones Previstas

- VirusTotal
- AlienVault OTX
- AbuseIPDB
- URLHaus
- Shodan

---

## 9. SOAR (LEGATUS)

### Shuffle

Estado:

```text
Aprobado
```

#### Funciones

- Automatización
- Orquestación
- Integraciones

#### Casos de Uso

- IOC Enrichment
- Alert to Case
- Reporting
- Notifications

#### Ventajas

- Open Source
- Enfoque SOC
- Integración con TheHive

---

## 10. Artificial Intelligence (CONSILIUM)

CONSILIUM representa la capa de inteligencia artificial multiagente.

Agentes:

- OPTIO
- EXPLORATOR
- ARCHITECTUS
- SCRIBA
- TABULARIUS

### Ollama

Estado:

```text
Aprobado
```

#### Funciones

- Runtime autogestionado de modelos
- Inferencia privada

#### Motivos

- Sin cargos por uso de APIs de modelos; el cómputo en la nube sí genera costos
- Los datos permanecen en infraestructura cloud controlada por SPQR-INTELL, sin enviarse a APIs de modelos de terceros

### Qwen 2.5

Estado:

```text
Aprobado
```

#### Uso Previsto

- Triage
- Hunting
- Clasificación

#### Motivos

- Excelente rendimiento analítico

### Llama 3

Estado:

```text
Aprobado
```

#### Uso Previsto

- Reporting
- Explicaciones
- Documentación

### LangGraph

Estado:

```text
Aprobado
```

#### Funciones

- Orquestación multiagente
- Workflows de IA

#### Casos de Uso

- OPTIO (triaje)
- ARCHITECTUS (ingeniería de detección y QA)
- SCRIBA (reporting)
- EXPLORATOR (hunting e investigación)

---

## 11. Threat Intelligence

### AlienVault OTX

Estado:

```text
Aprobado
```

### VirusTotal

Estado:

```text
Aprobado
```

### AbuseIPDB

Estado:

```text
Aprobado
```

### URLHaus

Estado:

```text
Aprobado
```

### Shodan

Estado:

```text
Aprobado
```

---

## 12. PKI y Certificados

### Step-CA

Estado:

```text
Aprobado
```

#### Funciones

- PKI interna
- Emisión de certificados
- Rotación

#### Ventajas

- Ligero
- Open Source

---

## 13. Reverse Proxy

### Traefik

Estado:

```text
Aprobado
```

#### Funciones

- Reverse Proxy
- TLS
- Routing

#### Motivos

- Integración nativa con Docker
- Menor complejidad operativa

---

## 14. Gestión de Secretos

### Docker Secrets

Estado:

```text
Aprobado
```

#### Uso

Fase inicial.

### HashiCorp Vault

Estado:

```text
Evaluación Futura
```

#### Uso

MSSP y producción avanzada.

---

## 15. Gestión Documental

### Obsidian

Estado:

```text
Aprobado
```

#### Funciones

- Blueprint
- Arquitectura
- Runbooks
- Investigación

#### Ventajas

- Markdown nativo
- Mermaid
- Git Friendly

---

## 16. Control de Versiones

### Git

Estado:

```text
Aprobado
```

#### Alcance

- Arquitectura
- Detecciones
- Automatizaciones
- Configuraciones
- Scripts

---

## 17. Detection Engineering (CENTURIO)

CENTURIO representa el motor de detección de SPQR-INTELL.

### Sigma

Estado:

```text
Aprobado
```

#### Funciones

- Detections as Code
- Correlación portable

### MITRE ATT&CK

Estado:

```text
Aprobado
```

#### Funciones

- Threat Modeling
- Cobertura
- Reporting

### YARA

Estado:

```text
Evaluación Futura
```

#### Uso Previsto

- Malware Analysis
- IOC Detection

---

## 18. Herramientas Futuras

### MISP

Threat Intelligence Platform

Estado:

```text
Evaluación Futura
```

### Grafana

Observabilidad

Estado:

```text
Evaluación Futura
```

### Prometheus

Métricas

Estado:

```text
Evaluación Futura
```

### Vector

Pipeline de telemetría para recolectar, transformar, normalizar, filtrar y enrutar eventos, con posible aplicación inicial a los logs de Suricata y Zeek.

Estado:

```text
Evaluación Futura
```

#### Recomendación de Evaluación

Evaluarlo si las pruebas muestran que se necesita unificar el procesamiento de fuentes heterogéneas o enrutar eventos a más de un destino. Compararlo con la ruta de ingesta aprobada y con los colectores propuestos para VIGILES; no incorporarlo junto con otros colectores sin una necesidad medida. Validar compatibilidad de formatos, confiabilidad de entrega, consumo de recursos y mantenimiento. Su evaluación no define por sí sola la ruta de ingesta de Wazuh.

### Redpanda

Bus de eventos compatible con la API de Kafka que puede desacoplar productores y consumidores, amortiguar picos de ingesta, conservar eventos para reprocesamiento y distribuirlos a varios destinos, como OpenSearch y una posible evolución analítica futura.

Estado:

```text
Evaluación Futura
```

#### Recomendación de Evaluación

Evaluarlo únicamente si las mediciones justifican buffering durable, replay de eventos o consumidores independientes. El promedio estimado de 50 GB diarios no basta por sí solo para justificarlo; deben medirse picos, latencia, pérdida tolerable y necesidades de recuperación. Su adopción añadiría operación de estado, almacenamiento, seguridad, monitoreo, respaldos, alta disponibilidad y costo. No sustituye a Wazuh ni determina automáticamente cómo integrarlo con PRAETORIUM.

---

## 19. Dependencias y Versiones

> Versiones objetivo para la implementación inicial cloud de SPQR-INTELL en AWS o GCP. La selección final del proveedor está pendiente.

### Principios de Versionado

#### Estabilidad Primero

Se priorizarán:

- Versiones LTS
- Releases estables
- Versiones ampliamente adoptadas

#### Flujo de Actualización

```text
Laboratorio
↓
Staging
↓
Producción
```

### Matriz de Componentes

| Categoría | Componente | Versión Objetivo | Estado |
|---|---|---|---|
| CASTRUM | Ubuntu Server | 24.04 LTS | ✅ |
| CASTRUM | Docker Engine | Última estable soportada | ✅ |
| CASTRUM | Docker Compose Plugin | Última estable soportada | ✅ |
| CASTRUM | Traefik | 3.x | ✅ |
| CASTRUM | Step-CA | Última estable | ✅ |
| SPECULATOR | Wazuh Agent | Última estable | ✅ |
| PRAETORIUM | Wazuh | 4.x | ✅ |
| PRAETORIUM | OpenSearch | 2.x | ✅ |
| PRAETORIUM | OpenSearch Dashboards | 2.x | ✅ |
| PRAETORIUM | ClickHouse | Por evaluar | Evaluación avanzada; fuera del MVP |
| VIGILES | Suricata | 7.x | ✅ |
| VIGILES | Zeek | Última estable | ✅ |
| TRIBUNUS | TheHive | 5.x | ✅ |
| TRIBUNUS | Cortex | 3.x | ✅ |
| LEGATUS | Shuffle | Última estable | ✅ |
| CONSILIUM | Ollama | Última estable | ✅ |
| CONSILIUM | LangGraph | Última estable | ✅ |
| CASTRUM | Vault | Última estable | Evaluación futura |
| CENTURIO | Sigma | Última estable | ✅ |
| CENTURIO | MITRE ATT&CK | Última Enterprise Matrix | ✅ |
| CENTURIO | YARA | Última estable | Evaluación futura |
| CASTRUM | Terraform | 1.x | Aprobado |
| VIGILES / PRAETORIUM | Vector | Por evaluar | Evaluación futura |
| PRAETORIUM | Redpanda | Por evaluar | Evaluación futura |

---

## 20. Matriz de Dependencias

| Componente | Dependencias |
|---|---|
| Wazuh Dashboard | Wazuh, OpenSearch |
| OpenSearch Dashboards | OpenSearch |
| TheHive | OpenSearch, Cortex |
| Cortex | APIs externas |
| Shuffle | TheHive, OpenSearch, Cortex |
| Ollama | Docker |
| LangGraph | Ollama |
| OPTIO | LangGraph, Ollama, OpenSearch |
| EXPLORATOR | LangGraph, Ollama, OpenSearch |
| ARCHITECTUS | LangGraph, Ollama, Sigma |
| SCRIBA | LangGraph, Ollama, TheHive |
| TABULARIUS | LangGraph, Obsidian |
| Traefik | Docker, Step-CA |
| Step-CA | Docker |

### Dependencias Críticas

#### OpenSearch

Impacto:

```text
SIEM
Hunting
IR
SOAR
AI
```

#### Docker

Impacto:

```text
Toda la plataforma
```

#### TheHive

Impacto:

```text
Case Management
Incident Response
```

---

## 21. Compatibilidad Cloud

| Componente | AWS | GCP |
|---|---|---|
| Docker | ✅ | ✅ |
| Wazuh | ✅ | ✅ |
| OpenSearch | ✅ | ✅ |
| Suricata | ✅ | ✅ |
| Zeek | ✅ | ✅ |
| TheHive | ✅ | ✅ |
| Cortex | ✅ | ✅ |
| Shuffle | ✅ | ✅ |
| Ollama | ✅ | ✅ |
| LangGraph | ✅ | ✅ |
| Step-CA | ✅ | ✅ |
| Traefik | ✅ | ✅ |

La compatibilidad indicada es una referencia de diseño; no implica que los despliegues en AWS o GCP ya estén implementados o validados.

### Servicios Específicos Cloud

#### AWS

```text
CloudTrail
GuardDuty
Security Hub
Bedrock
```

#### GCP

```text
Cloud Audit Logs
Security Command Center
Vertex AI
```

---

## 22. Política de Gestión de Versiones

### Actualizaciones

#### Mensual

- Docker
- Wazuh
- OpenSearch

#### Trimestral

- Revisión del stack completo
- Dependencias IA

#### Semestral

- Reevaluación tecnológica
- Incorporación de nuevas herramientas

### Compatibilidades Obligatorias

```text
Wazuh ↔ OpenSearch
OpenSearch ↔ Dashboards
TheHive ↔ Cortex
Shuffle ↔ Integraciones
Ollama ↔ Modelos
```

---

## 23. Resumen del Stack MVP

```text
SPQR-INTELL

CASTRUM
├── Ubuntu Server
├── Docker
├── Docker Compose
├── Traefik
└── Step-CA

SPECULATOR
└── Wazuh Agent

VIGILES
├── Suricata
└── Zeek

PRAETORIUM
├── Wazuh
├── OpenSearch
├── OpenSearch Dashboards
└── ClickHouse (Roadmap)

CENTURIO
├── Sigma
├── MITRE ATT&CK
└── YARA (Futuro)

TRIBUNUS
├── TheHive
└── Cortex

LEGATUS
└── Shuffle

CONSILIUM
├── Ollama
├── Qwen
├── Llama
├── LangGraph
└── RAG (Futuro)

IMPERIUM
└── Governance & MSSP Controls
```

---

## 24. Estado de Aprobación

| Capa o Capacidad | Estado |
|---|---|
| CASTRUM | ✅ Aprobado |
| SPECULATOR | ✅ Aprobado |
| PRAETORIUM | ✅ Aprobado |
| VIGILES | ✅ Aprobado |
| CENTURIO | ✅ Aprobado |
| TRIBUNUS | ✅ Aprobado |
| LEGATUS | ✅ Aprobado |
| CONSILIUM | ✅ Aprobado |
| IMPERIUM | ✅ Aprobado |
| Threat Intelligence | ✅ Aprobado |
| Gestión documental | ✅ Aprobado |
| Preparación MSSP | ✅ Compatible |
| AWS | ✅ Opción cloud aprobada; despliegue por validar |
| GCP | ✅ Opción cloud aprobada; despliegue por validar |

### Última Revisión

Estado Arquitectónico:

```text
Aprobado para una implementación cloud-first. AWS y GCP son opciones; la selección final del proveedor queda pendiente.
```
