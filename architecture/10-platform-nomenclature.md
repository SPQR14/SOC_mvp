# Platform Nomenclature

> Este documento define la nomenclatura oficial de producto utilizada por la plataforma.
>
> El objetivo es desacoplar la identidad funcional de la plataforma respecto a las herramientas específicas utilizadas en cada capa.
>
> Los nombres definidos aquí representan conceptos arquitectónicos permanentes.
>
> Las herramientas subyacentes podrán evolucionar con el tiempo sin alterar la identidad funcional del sistema. 

---

# Objetivo

La plataforma utiliza una nomenclatura inspirada en la estructura militar del Imperio Romano.

El propósito es:

- Simplificar la comunicación.
- Desacoplar arquitectura y tecnología.
- Facilitar branding futuro.
- Mantener coherencia documental.
- Definir una taxonomía estable.

---

# Nombre Oficial de la Plataforma

## SPQR-INTELL

### Expansión

```text
SPQR-INTELL

Autonomous & AI-Native Security Operations Platform
```

Propósito:

Plataforma cloud de operaciones de seguridad asistida por inteligencia artificial, diseñada para evolucionar hacia una arquitectura MSSP multi-tenant sobre AWS o GCP. 

---

# Principios de Nomenclatura

## Regla 1

Los nombres romanos representan capacidades.

No representan herramientas.

---

### Ejemplo

```text
PRAETORIUM

≠

Wazuh
```

---

```text
PRAETORIUM

=

SIEM Core
```

---

## Regla 2

Las herramientas podrán cambiar.

La función permanece.

---

### Ejemplo

Hoy:

```text
PRAETORIUM

↓

Wazuh
+
OpenSearch
```

---

Mañana:

```text
PRAETORIUM

↓

Elastic
```

---

La nomenclatura no cambia.

---

## Regla 3

La documentación funcional utilizará primero la denominación romana.

La herramienta se documentará como implementación.

---

### Ejemplo

```text
PRAETORIUM

Implementado actualmente mediante:

- Wazuh
- OpenSearch
```

---

# Mapa Oficial de Componentes

## CASTRUM

### Significado

Campamento Fortificado Romano.

---

### Rol Arquitectónico

Infraestructura Base.

---

### Responsabilidades

- Docker
- Docker Compose
- Redes
- Traefik
- Step-CA
- TLS
- Backup
- Hardening

---

### Componentes Actuales

```text
Ubuntu Server

Docker

Docker Compose

Traefik

Step-CA
```



---

# SPECULATOR

### Significado

Explorador y espía imperial.

---

### Rol Arquitectónico

Inteligencia de endpoints.

---

### Responsabilidades

- Telemetría local
- Procesos
- Archivos
- Red
- Actividad de usuario

---

### Implementación Actual

```text
Wazuh Agent
```

### Implementaciones Futuras o por Evaluar

- Sysmon
- Futuro Kernel Agent
- Velociraptor



---

# VIGILES

### Significado

Guardia nocturna y fuerza de patrulla.

---

### Rol Arquitectónico

Detección de red (Network Detection and Response, NDR).

---

### Responsabilidades

- IDS
- Metadata
- Hunting
- Visibilidad de red

---

### Implementación Actual

```text
Suricata

Zeek
```



---

# PRAETORIUM

### Significado

Cuartel General de Campaña.

---

### Rol Arquitectónico

Security Data Platform / SIEM.

---

### Responsabilidades

- Ingesta
- Correlación
- Indexación
- Hunting
- Retención

---

### Implementación Actual

```text
Wazuh

OpenSearch
```

---

### Componentes Asociados

- Dashboards
- Índices
- Queries
- Alertas
- ClickHouse (roadmap; no forma parte del MVP inicial)



---

# CENTURIO

### Significado

Centurión.

---

### Rol Arquitectónico

Motor de Detección.

---

### Responsabilidades

- ATT&CK Mapping
- Correlación
- Reglas
- Casos de uso

---

### Implementación Actual

```text
Sigma

Wazuh Rules

Suricata Rules

ATT&CK
```



---

# TRIBUNUS

### Significado

Tribuno Militar.

---

### Rol Arquitectónico

Respuesta a incidentes.

---

### Responsabilidades

- Casos
- Evidencias
- IOC
- Investigaciones

---

### Implementación Actual

```text
TheHive

Cortex
```



---

# LEGATUS

### Significado

Legado de Legión.

---

### Rol Arquitectónico

SOAR.

---

### Responsabilidades

- Automatización
- Orquestación
- Integraciones

---

### Implementación Actual

```text
Shuffle
```



---

# CONSILIUM

### Significado

Consejo de Guerra.

---

### Rol Arquitectónico

Capa de Inteligencia Artificial.

---

### Responsabilidades

- Triage
- Hunting
- Reporting
- Detección asistida
- Consulta de conocimiento

---

### Componentes Base

```text
API de modelo fundacional (proveedor/modelo pendientes)
LangGraph
Skills por agente
RAG (obligatorio; implementación pendiente de ADR-012 y ADR-013)
Knowledge Base
```



---

# Agentes del CONSILIUM

> La investigación de incidentes forma parte de EXPLORATOR y la validación de calidad (QA) forma parte de ARCHITECTUS. No son agentes adicionales.

## OPTIO

### Rol

Triage Agent.

---

### Responsabilidades

- Priorización
- Clasificación
- ATT&CK Mapping inicial



---

## EXPLORATOR

### Rol

Threat Hunter Agent.

---

### Responsabilidades

- Hipótesis
- Análisis
- Hunting
- Investigación de incidentes



---

## ARCHITECTUS

### Rol

Detection Engineer Agent.

---

### Responsabilidades

- Sigma
- Reglas
- Casos de uso
- Validación de calidad de reglas (función QA de ARCHITECTUS)



---

## SCRIBA

### Rol

Reporting Agent.

---

### Responsabilidades

- Informes técnicos
- Informes ejecutivos
- Postmortems



---

## TABULARIUS

### Rol

Knowledge Agent.

---

### Responsabilidades

- RAG
- Runbooks
- Blueprint
- Casos históricos



---

# IMPERIUM

### Significado

Poder Supremo y Gobierno.

---

### Rol Arquitectónico

Gobierno de plataforma (IMPERIUM).

---

### Responsabilidades

- RBAC
- Compliance
- Multi-Tenancy
- SLAs
- Auditoría

---

### Componentes Asociados

- Gobierno de plataforma
- Controles MSSP



---

# Arquitectura Conceptual

```mermaid
flowchart TB

SPECULATOR

--> PRAETORIUM

VIGILES

--> PRAETORIUM

PRAETORIUM

--> CENTURIO

CENTURIO

--> TRIBUNUS

TRIBUNUS

--> LEGATUS

LEGATUS

--> CONSILIUM

CONSILIUM

--> Reporting

IMPERIUM

-.-

SPECULATOR

IMPERIUM

-.-

VIGILES

IMPERIUM

-.-

PRAETORIUM

IMPERIUM

-.-

CENTURIO

IMPERIUM

-.-

TRIBUNUS

IMPERIUM

-.-

LEGATUS

IMPERIUM

-.-

CONSILIUM
```

---

# Uso Obligatorio en la Documentación

Los siguientes nombres deberán utilizarse como referencia principal:

| Componente | Nombre Oficial |
|------------|---------------|
| Endpoint Intelligence | SPECULATOR |
| Network Detection | VIGILES |
| Security Data Platform / SIEM | PRAETORIUM |
| Detection Engineering | CENTURIO |
| Incident Response | TRIBUNUS |
| Security Orchestration, Automation and Response | LEGATUS |
| Artificial Intelligence | CONSILIUM |
| Governance and MSSP Controls | IMPERIUM |
| Cloud Platform Foundation | CASTRUM |



---

# Relación con ADR

Esta nomenclatura se considera una decisión arquitectónica oficial.

Debe existir un ADR asociado:

```text
ADR-017

Platform Nomenclature
```

---

# Estado

```text
Status

Accepted
```

---

# Última Revisión

```text
Nomenclatura oficial aprobada para SPQR-INTELL.
```

# Convenciones de Uso y Versionado

> Esta sección define cómo debe utilizarse la nomenclatura SPQR-INTELL en toda la documentación del proyecto.
>
> El objetivo es garantizar consistencia entre Blueprint, Architecture, ADRs, Runbooks, Detecciones, Automatizaciones, IA y futuros componentes MSSP.

---

# Principio Fundamental

La nomenclatura romana representa:

```text
Capacidades Arquitectónicas
```

No representa herramientas específicas.

---

## Ejemplo Correcto

```text
PRAETORIUM

SIEM Core
```

Implementación actual:

```text
Wazuh

OpenSearch
```

---

## Ejemplo Incorrecto

```text
PRAETORIUM = Wazuh
```

---

# Jerarquía Oficial

## Nivel 1

Plataforma

```text
SPQR-INTELL
```

---

## Nivel 2

Capas Arquitectónicas

```text
CASTRUM

SPECULATOR

VIGILES

PRAETORIUM

CENTURIO

TRIBUNUS

LEGATUS

CONSILIUM

IMPERIUM
```

---

## Nivel 3

Agentes IA

```text
OPTIO

EXPLORATOR

ARCHITECTUS

SCRIBA

TABULARIUS
```

---

## Nivel 4

Implementaciones Técnicas

Ejemplos:

```text
PRAETORIUM

↓

Wazuh

OpenSearch
```

---

```text
TRIBUNUS

↓

TheHive

Cortex
```

---

```text
LEGATUS

↓

Shuffle
```

---

# Convención Documental

## Blueprint

Usar la nomenclatura romana como identidad principal de las capacidades, responsabilidades y relaciones arquitectónicas. Se permiten nombres de herramientas, productos, protocolos y detalles técnicos cuando sean necesarios para describir la implementación; deben aparecer subordinados a la capacidad SPQR correspondiente y no sustituir su identidad.

Cuando se describan tecnologías concretas, distinguir su estado con etiquetas como **Implementación actual**, **Evaluación** o **Roadmap**, según corresponda. No presentar una opción futura o en evaluación como decisión aprobada.

```text
Identidad principal: Nomenclatura Romana

Detalle: implementación técnica explícita y con estado documentado
```

---

### Correcto

```text
PRAETORIUM recibe telemetría de SPECULATOR y VIGILES.

Implementación actual:
Wazuh y OpenSearch
```

---

### Incorrecto

```text
PRAETORIUM = Wazuh
```

Wazuh puede describir una implementación de PRAETORIUM, pero no reemplaza la identidad de la capacidad.

---

## Architecture

Utilizar:

```text
Nomenclatura Romana

+

Implementación Actual
```

---

### Correcto

```text
PRAETORIUM

(Wazuh + OpenSearch)
```

---

## ADR

Utilizar ambos nombres.

---

### Ejemplo

```text
ADR-004

PRAETORIUM

(Wazuh as Primary SIEM)
```

---

## Runbooks

Utilizar nombre arquitectónico.

---

### Ejemplo

```text
TRIBUNUS Incident Workflow
```

---

## Detecciones

No utilizar nomenclatura romana.

---

### Correcto

```text
Sigma Rule

Wazuh Rule

Suricata Rule
```

---

### Incorrecto

```text
CENTURIO Rule
```

---

# Convención para Diagramas

## Diagramas Estratégicos

Usar únicamente:

```text
PRAETORIUM

TRIBUNUS

CONSILIUM
```

---

## Diagramas Técnicos

Usar:

```text
PRAETORIUM

(Wazuh + OpenSearch)
```

---

# Convención para IA

Los agentes deben utilizar siempre:

```text
Nombre arquitectónico
```

como referencia funcional.

---

### Ejemplo

```text
CONSILIUM recibió contexto desde
PRAETORIUM.
```

---

# Convención para MSSP

La nomenclatura es global.

No depende del cliente.

---

### Correcto

```text
Tenant-A

↓

PRAETORIUM
```

---

### Incorrecto

```text
PRAETORIUM-A

PRAETORIUM-B
```

---

# Versionado Semántico

La nomenclatura seguirá la siguiente clasificación.

---

## Nivel 1

Cambio Editorial

Ejemplos:

- Corrección ortográfica.
- Ajustes de descripción.

Impacto:

```text
No requiere ADR
```

---

## Nivel 2

Cambio de Implementación

Ejemplo:

```text
PRAETORIUM

Wazuh

↓

Elastic
```

Impacto:

```text
No cambia la arquitectura.
```

Requiere:

- ADR
- Actualización Technology Stack

---

## Nivel 3

Cambio Funcional

Ejemplo:

```text
Nueva capa arquitectónica.
```

Impacto:

```text
Modifica la arquitectura.
```

Requiere:

- ADR
- Blueprint Update

---

## Nivel 4

Cambio de Nomenclatura

Ejemplo:

```text
PRAETORIUM

↓

Nuevo Nombre
```

Impacto:

```text
Cambio estructural de plataforma.
```

Requiere:

- ADR específico
- Revisión completa de documentación

---

# Fuente de Verdad

La definición oficial de nomenclatura reside únicamente en:

```text
architecture/10-platform-nomenclature.md
```

---

# Documentos Dependientes

Deben mantenerse alineados:

- README.md
- AI_CONTEXT.md
- ADRs
- Blueprint
- Runbooks
- Threat Hunting
- Reporting

---

# Reglas para Asistentes IA

Toda IA que analice este repositorio debe asumir:

1. La nomenclatura romana representa capacidades.
2. Las herramientas pueden cambiar.
3. La arquitectura tiene prioridad sobre la implementación.
4. Los ADR son la fuente de verdad para decisiones.
5. Este documento es la fuente de verdad para nomenclatura.

---

# Estado

```text
Status

Accepted
```

---

# Última Revisión

```text
SPQR-INTELL

Platform Nomenclature v1.0
```