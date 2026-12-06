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

La arquitectura busca conservar opciones de despliegue en AWS y GCP y evitar dependencias exclusivas de un proveedor cuando exista una alternativa viable. Esto es un objetivo de portabilidad; no garantiza una migración automática ni establece un tiempo de migración entre nubes.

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
| PRAETORIUM | Security Data Platform: ingesta, correlación, indexación, búsqueda, hunting y retención de datos. | Wazuh, OpenSearch y Wazuh Dashboard como única interfaz del MVP; ClickHouse en roadmap. |
| VIGILES | Detección y visibilidad de red. | Suricata y Zeek. |
| CENTURIO | Motor de detección: reglas, correlación, ATT&CK mapping y casos de uso. | Sigma, reglas de Wazuh, reglas de Suricata y MITRE ATT&CK; YARA a futuro. |
| TRIBUNUS | Gestión de casos, evidencias, IOC e investigaciones de incidentes. | TheHive y Cortex. |
| LEGATUS | Automatización, orquestación e integraciones de respuesta. | Shuffle. |
| CONSILIUM | Inteligencia artificial multiagente para triage, hunting, reporting y consulta de conocimiento. | LangGraph y skills por agente; API de modelo fundacional con proveedor y modelo pendientes. RAG es obligatorio según ADR-011; su implementación está pendiente de ADR-012 y ADR-013. |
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

K3s no forma parte del MVP. Reevaluarlo únicamente si requisitos demostrables de operación multi-host, disponibilidad, escalado o aislamiento exceden lo que Docker Compose puede cubrir; cualquier adopción requiere una decisión arquitectónica posterior.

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
- Provisión de datos para Wazuh Dashboard
- Hunting

#### Ventajas

- Escalable
- Open Source
- API potente

#### Riesgos

- Consumo elevado de RAM
- Crecimiento continuo de almacenamiento
- La compatibilidad con Wazuh Dashboard debe validarse con las versiones seleccionadas.

### Wazuh Dashboard

Estado:

```text
Aprobado para el MVP; compatibilidad con OpenSearch pendiente de validación
```

#### Funciones

- Visualización y análisis de eventos de seguridad de Wazuh
- Dashboards de amenazas, vulnerabilidades, FIM y cumplimiento
- Administración de la configuración y monitoreo del estado de Wazuh

#### Relación con OpenSearch

Wazuh Dashboard será la única interfaz de PRAETORIUM en el MVP. OpenSearch se mantiene como plataforma de datos y búsqueda; OpenSearch Dashboards no se desplegará como una segunda interfaz. La documentación oficial de Wazuh describe Wazuh Indexer como parte de su stack central, por lo que la compatibilidad de Wazuh Dashboard con el OpenSearch seleccionado debe comprobarse con las versiones, autenticación e integración de API definidas para el proyecto antes de producción.

Esta decisión se registra en [ADR-019](adr/ADR-019-wazuh-dashboard-mvp-interface.md). Wazuh Indexer no queda seleccionado; su evaluación condicional se documenta en Herramientas Futuras.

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

La ruta recomendada para el MVP es recolectar los logs locales de Suricata y Zeek mediante Wazuh Agent en el sensor y enviarlos a Wazuh Manager en PRAETORIUM, que los procesa antes de su indexación en OpenSearch. Esta ruta está sujeta a una prueba de formatos, decodificación, volumen, pérdida de eventos y retención. No se debe mantener una segunda ruta directa a OpenSearch sin una necesidad definida. Filebeat y Metricbeat son candidatos de evaluación futura, no componentes instalados. Vector también permanece como candidato futuro.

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

### API de Modelo Fundacional

La inferencia de CONSILIUM consumirá un modelo fundacional mediante API. No se implementará Ollama ni un runtime local de modelos. Las skills de OPTIO, EXPLORATOR, ARCHITECTUS, SCRIBA y TABULARIUS se definirán en la aplicación y no dependerán de funciones exclusivas de un proveedor.

Estado:

```text
Estrategia de API aprobada; proveedor y modelo pendientes
```

La estrategia está registrada en ADR-018, que sustituye el runtime de Ollama definido en ADR-009. El proveedor, el endpoint, el modelo y su versión no están seleccionados.

La nube del cliente y el proveedor del modelo son independientes. CONSILIUM no se conectará directamente a las cuentas de los clientes ni recibirá sus credenciales: el acceso se mediará mediante conectores por tenant con permisos mínimos. Solo se enviará a la API el contexto autorizado y minimizado. Si la ruta cruza proveedores cloud, su transferencia, residencia y tratamiento de datos deben aprobarse antes de habilitarla para el tenant. Para el MVP se recomienda un gateway central de modelos y una ruta de API.

### Skills por Agente

Cada skill delimitará el propósito del agente, instrucciones, herramientas permitidas, fuentes de datos autorizadas, formato de entrada y salida, controles de aprobación y pruebas de evaluación. Los permisos efectivos se aplicarán en la aplicación, no solo mediante instrucciones al modelo.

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

### Wazuh Indexer

Backend de indexación y búsqueda del stack oficial de Wazuh. No está seleccionado para SPQR-INTELL; OpenSearch permanece como la plataforma de datos aprobada.

Estado:

```text
Evaluación Futura, solo si falla la compatibilidad entre Wazuh Dashboard y OpenSearch
```

#### Beneficio Potencial

Podría ofrecer una ruta de integración soportada por el stack Wazuh si las pruebas demuestran que Wazuh Dashboard no funciona de forma fiable con el OpenSearch seleccionado.

#### Etapa Ideal

Evaluación antes de producción y solo ante evidencia de incompatibilidad. Su adopción requeriría comparar funciones, migración, operación y compatibilidad, además de revisar ADR-005; no se desplegará en paralelo con OpenSearch por defecto.

### Vector

Pipeline de telemetría para recolectar, transformar, normalizar, filtrar y enrutar eventos, con posible aplicación inicial a los logs de Suricata y Zeek.

Estado:

```text
Evaluación Futura
```

#### Recomendación de Evaluación

Evaluarlo si las pruebas muestran que se necesita unificar el procesamiento de fuentes heterogéneas o enrutar eventos a más de un destino. Compararlo con la ruta de ingesta aprobada y con los colectores propuestos para VIGILES; no incorporarlo junto con otros colectores sin una necesidad medida. Validar compatibilidad de formatos, confiabilidad de entrega, consumo de recursos y mantenimiento. Su evaluación no define por sí sola la ruta de ingesta de Wazuh.

#### Etapa Ideal

Post-MVP, después de validar la ruta con Wazuh Agent. Considerarlo antes de ampliar VIGILES si se comprueba que hace falta una canalización común o varios destinos; compararlo con Filebeat y evitar colectores redundantes.

### Redpanda

Bus de eventos compatible con la API de Kafka que puede desacoplar productores y consumidores, amortiguar picos de ingesta, conservar eventos para reprocesamiento y distribuirlos a varios destinos, como OpenSearch y una posible evolución analítica futura.

Estado:

```text
Evaluación Futura
```

#### Recomendación de Evaluación

Evaluarlo únicamente si las mediciones justifican buffering durable, replay de eventos o consumidores independientes. El promedio estimado de 50 GB diarios no basta por sí solo para justificarlo; deben medirse picos, latencia, pérdida tolerable y necesidades de recuperación. Su adopción añadiría operación de estado, almacenamiento, seguridad, monitoreo, respaldos, alta disponibilidad y costo. No sustituye a Wazuh ni determina automáticamente cómo integrarlo con PRAETORIUM.

#### Etapa Ideal

Post-MVP, antes de incorporar consumidores independientes o una ruta analítica adicional, solo si las pruebas de carga y recuperación demuestran una necesidad. No se requiere para el flujo base de VIGILES por el volumen promedio estimado.

### Filebeat

Recolector y transportador de logs que puede seguir archivos locales y enviar eventos a destinos centrales.

Estado:

```text
Evaluación Futura
```

#### Beneficio Potencial

Podría ofrecer una ruta dedicada para transportar logs de Suricata y Zeek si la recolección mediante Wazuh Agent no satisface los requisitos de formatos, volumen o entrega.

#### Etapa Ideal

Evaluación post-MVP, solo después de medir una limitación de la ruta aprobada. Compararlo con Vector y evitar desplegar ambos colectores para la misma fuente sin una justificación explícita.

### Metricbeat

Recolector de métricas de host y servicios.

Estado:

```text
Evaluación Futura
```

#### Beneficio Potencial

Podría aportar métricas de salud de los sensores, como uso de recursos y estado operativo, si la observabilidad disponible no cubre esas necesidades.

#### Etapa Ideal

Evaluación post-MVP, después de definir las métricas operativas requeridas para VIGILES y compararlo con la estrategia de observabilidad que se adopte. Evitar duplicar recolectores de métricas.

### AWS Traffic Mirroring

Capacidad del proveedor cloud para entregar una copia del tráfico de red de las fuentes seleccionadas a un destino de análisis.

Estado:

```text
Evaluación Futura
```

#### Beneficio Potencial

Podría dar visibilidad de red a sensores de VIGILES en AWS sin colocar Suricata o Zeek en línea con el tráfico de producción.

#### Etapa Ideal

Después de seleccionar AWS como proveedor y antes de habilitar VIGILES en producción. Validar fuentes compatibles, cobertura, pérdida de paquetes, costo y requisitos de privacidad y residencia. No es una decisión ni una implementación aprobada.

### Google Cloud Packet Mirroring

Capacidad del proveedor cloud para entregar una copia del tráfico de red de las fuentes seleccionadas a un destino de análisis.

Estado:

```text
Evaluación Futura
```

#### Beneficio Potencial

Podría dar visibilidad de red a sensores de VIGILES en GCP sin colocar Suricata o Zeek en línea con el tráfico de producción.

#### Etapa Ideal

Después de seleccionar GCP como proveedor y antes de habilitar VIGILES en producción. Validar fuentes compatibles, cobertura, pérdida de paquetes, costo y requisitos de privacidad y residencia. No es una decisión ni una implementación aprobada.

### Modelos Fundacionales mediante API

La estrategia de consumir un modelo por API está aprobada, pero ningún modelo ni proveedor está seleccionado. Las siguientes opciones son evaluaciones futuras, no componentes aprobados. Gemini 4 es candidato preferente para una prueba si GCP se selecciona; la evaluación completa está en [Evaluación de modelos de IA](../docs/evaluations/foundation-models.md).

| Opción | Descripción | Beneficio potencial | Etapa ideal |
|---|---|---|---|
| Google Gemini 4 Neon; Carbon para casos complejos | Modelos de API con capacidades multimodales y de uso de herramientas. | Posible alineación con GCP y capacidades de contexto amplio; puede apoyar skills de análisis e investigación. | Prueba comparativa después de seleccionar la ruta cloud y antes de liberar agentes en producción. |
| Anthropic Claude Sonnet 5.5; Fable 5.2 para casos complejos | Modelos de API con uso de herramientas y capacidades multilingües. | Alternativa para comparar calidad de investigación, recuperación con fuentes y flujos agénticos. | Misma prueba comparativa previa a producción; validar endpoint, privacidad, residencia y costo. |
| OpenAI GPT-6.2 Sol; Astra para casos complejos | Modelos de API con herramientas para agentes y distintas capacidades de razonamiento. | Opción generalista para establecer una línea base y comparar tareas de triaje y análisis complejo. | Misma prueba comparativa previa a producción; validar endpoint, privacidad, residencia y costo. |
| Mistral Large 4 | Modelo de API presentado por su proveedor para flujos agénticos, código y ciberseguridad. | Alternativa adicional para comparar generación de detecciones y evitar limitar la evaluación a un solo proveedor. | Incluir en la prueba previa a producción si cumple los requisitos de datos, idioma, herramientas y disponibilidad. |

Las rutas para ejecutar estas APIs son una decisión separada de la selección del modelo:

| Ruta | Descripción | Beneficio potencial | Etapa ideal |
|---|---|---|---|
| AWS Bedrock | Servicio cloud para consumir modelos fundacionales mediante API. | Podría integrar acceso, operación y facturación con AWS si se elige ese proveedor y el modelo requerido está disponible en una región adecuada. | Evaluar después de seleccionar AWS y un modelo candidato, antes de producción. Estado: evaluación futura. |
| Google Vertex AI | Servicio cloud para acceder a modelos fundacionales mediante API. | Podría alinear la operación y controles del endpoint con GCP si se elige ese proveedor y el modelo requerido está disponible en una región adecuada. | Evaluar después de seleccionar GCP y un modelo candidato, antes de producción. Estado: evaluación futura. |

### Componentes de RAG por Evaluar

RAG es un requisito arquitectónico, pero ninguna de estas opciones está aprobada. Las evaluaciones deben cerrarse antes de iniciar la implementación operativa de TABULARIUS.

#### Bases Vectoriales (ADR-012)

| Opción | Descripción | Beneficio potencial | Etapa ideal |
|---|---|---|---|
| Chroma | Base de datos vectorial candidata. | Comparar su adecuación para recuperar conocimiento documental con filtros de tenant. | Evaluación técnica antes de la Fase 1 operativa de TABULARIUS. |
| Qdrant | Base de datos vectorial candidata. | Comparar recuperación, filtrado de metadatos, operación y recuperación ante fallas para un SOC multi-tenant. | Evaluación técnica antes de la Fase 1 operativa de TABULARIUS. |
| Weaviate | Base de datos vectorial candidata. | Comparar búsqueda y filtrado de conocimiento con las fuentes y controles de acceso del proyecto. | Evaluación técnica antes de la Fase 1 operativa de TABULARIUS. |
| OpenSearch Vector Engine | Capacidad vectorial candidata de OpenSearch. | Podría reducir componentes operados aparte al reutilizar PRAETORIUM, si satisface rendimiento, aislamiento y recuperación requeridos. | Evaluar junto con las alternativas antes de la Fase 1 operativa de TABULARIUS. |

#### Modelos de Embeddings (ADR-013)

| Opción | Descripción | Beneficio potencial | Etapa ideal |
|---|---|---|---|
| bge-m3 | Modelo candidato para generar embeddings de documentos y consultas. | Evaluar recuperación de contenido en español e inglés, documentación técnica, reglas Sigma y código. | Después de elegir la base vectorial y antes de indexar conocimiento para TABULARIUS. |
| nomic-embed-text | Modelo candidato para generar embeddings de documentos y consultas. | Comparar calidad, dimensiones, latencia, recursos y operación frente al conjunto de pruebas del proyecto. | Después de elegir la base vectorial y antes de indexar conocimiento para TABULARIUS. |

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
| PRAETORIUM | Wazuh Dashboard | 4.x (alineado con Wazuh) | Seleccionado para el MVP; integración con OpenSearch por validar |
| PRAETORIUM | ClickHouse | Por evaluar | Evaluación avanzada; fuera del MVP |
| VIGILES | Suricata | 7.x | ✅ |
| VIGILES | Zeek | Última estable | ✅ |
| TRIBUNUS | TheHive | 5.x | ✅ |
| TRIBUNUS | Cortex | 3.x | ✅ |
| LEGATUS | Shuffle | Última estable | ✅ |
| CONSILIUM | API de modelo fundacional | Por seleccionar | Estrategia aprobada; proveedor y modelo pendientes |
| CONSILIUM | LangGraph | Última estable | ✅ |
| CASTRUM | Vault | Última estable | Evaluación futura |
| CENTURIO | Sigma | Última estable | ✅ |
| CENTURIO | MITRE ATT&CK | Última Enterprise Matrix | ✅ |
| CENTURIO | YARA | Última estable | Evaluación futura |
| CASTRUM | Terraform | 1.x | Aprobado |
| VIGILES / PRAETORIUM | Vector | Por evaluar | Evaluación futura |
| PRAETORIUM | Redpanda | Por evaluar | Evaluación futura |
| VIGILES | Filebeat | Por evaluar | Evaluación futura |
| VIGILES | Metricbeat | Por evaluar | Evaluación futura |
| VIGILES | AWS Traffic Mirroring | Servicio del proveedor | Evaluación futura; solo si AWS es seleccionado |
| VIGILES | Google Cloud Packet Mirroring | Servicio del proveedor | Evaluación futura; solo si GCP es seleccionado |

---

## 20. Matriz de Dependencias

| Componente | Dependencias |
|---|---|
| Wazuh Dashboard | Wazuh Server/API, OpenSearch compatible; validar versiones, autenticación y permisos |
| TheHive | OpenSearch, Cortex |
| Cortex | APIs externas |
| Shuffle | TheHive, OpenSearch, Cortex |
| API de modelo fundacional | Proveedor y modelo pendientes; acceso mediante API |
| LangGraph | API de modelo fundacional seleccionada |
| OPTIO | LangGraph, API de modelo fundacional, OpenSearch |
| EXPLORATOR | LangGraph, API de modelo fundacional, OpenSearch |
| ARCHITECTUS | LangGraph, API de modelo fundacional, Sigma |
| SCRIBA | LangGraph, API de modelo fundacional, TheHive |
| TABULARIUS | LangGraph, API de modelo fundacional, RAG, Obsidian |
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
| API de modelo fundacional | Por validar* | Por validar* |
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

Bedrock y Vertex AI son rutas potenciales para consumir modelos mediante API; su mención no significa que estén seleccionados o aprobados. Su compatibilidad y tratamiento de datos deben validarse para el modelo, región y contrato elegidos.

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
OpenSearch ↔ Wazuh Dashboard (compatibilidad pendiente de prueba)
TheHive ↔ Cortex
Shuffle ↔ Integraciones
LangGraph ↔ API de modelo fundacional
```

`*` La compatibilidad cloud de la API depende del proveedor, endpoint, región y condiciones de servicio seleccionados; debe validarse antes de producción.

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
├── Wazuh Dashboard (única interfaz MVP)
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
├── LangGraph
├── Skills por agente
├── API de modelo fundacional (proveedor/modelo por seleccionar)
└── RAG (requisito; implementación pendiente)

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
| CONSILIUM | ✅ Capa y estrategia de API aprobadas; proveedor/modelo por seleccionar y RAG pendiente de implementación |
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
