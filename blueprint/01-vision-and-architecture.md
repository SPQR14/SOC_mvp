# SPQR-INTELL: Visión y Arquitectura

> Documento fundacional de la plataforma SOC.

>

> Este documento define qué estamos construyendo, por qué lo estamos construyendo y cuáles son los principios arquitectónicos que guiarán todas las decisiones futuras.

---

# 1. Propósito

## Misión

Diseñar e implementar una plataforma SOC moderna, portable y multi-tenant que permita proporcionar servicios de monitorización, detección, investigación, respuesta a incidentes y automatización de seguridad.

La plataforma se desplegará desde el inicio en infraestructura cloud basada en contenedores. AWS y GCP son las opciones candidatas; la selección final del proveedor queda pendiente. La arquitectura deberá evolucionar hacia un modelo SaaS o MSSP.

---

## Visión

Construir una plataforma capaz de:

- Monitorizar múltiples clientes.

- Detectar amenazas en tiempo real.

- Automatizar procesos de análisis.

- Incorporar asistentes basados en IA.

- Proporcionar visibilidad técnica y ejecutiva.

- Escalar desde laboratorio hasta MSSP.

---

# 2. Objetivos Estratégicos

## Corto Plazo

Construir la primera plataforma operada por SPQR-INTELL en AWS o GCP, manteniendo portabilidad y evitando dependencias críticas de servicios exclusivos de un proveedor. Evaluar por separado una futura modalidad on-premise para clientes con restricciones de uso de la nube; no forma parte del alcance inicial aprobado.

### Resultado esperado

- SIEM operativo

- Telemetría centralizada

- Casos de uso iniciales

- Procedimientos documentados

---

## Medio Plazo

Incorporar:

- Threat Hunting

- Incident Response

- SOAR

- IA aplicada a operaciones

### Resultado esperado

Capacidad para operar clientes piloto.

---

## Largo Plazo

Transformar la plataforma en una oferta MSSP.

### Resultado esperado

- Arquitectura multi-tenant

- Onboarding repetible

- Operaciones automatizadas

- Despliegue cloud validado en el proveedor seleccionado
- Portabilidad arquitectónica entre AWS y GCP

---

# 3. Principios de Diseño

Todas las decisiones técnicas futuras deberán respetar estos principios.

---

## Cloud Agnostic

La plataforma no dependerá de servicios exclusivos de un proveedor cloud.

### Correcto

- Wazuh

- OpenSearch

- Suricata

- Zeek

- TheHive

- Cortex

- Shuffle

- API de modelo fundacional (proveedor y modelo pendientes)

### Incorrecto como dependencia central

- GuardDuty

- Security Hub

- AWS Inspector

- Security Command Center

Estos servicios podrán integrarse posteriormente, pero nunca constituirán componentes críticos para el funcionamiento de la plataforma.

---

## Container First

Todos los servicios deberán poder ejecutarse mediante contenedores.

Tecnología inicial:

- Docker

- Docker Compose

Tecnologías futuras:

- Kubernetes

- K3s

- OpenShift

Fuera de alcance inicial.

---

## Automation First

Cualquier proceso repetitivo deberá diseñarse para su futura automatización.

Ejemplos:

- Enriquecimiento de IOC

- Creación de casos

- Generación de informes

- Clasificación de alertas

- Tareas de Threat Hunting

---

## AI Native

La IA se considera una capacidad fundamental de la plataforma.

No se tratará como una integración secundaria.

---

# 4. Alcance del Producto

## Capacidades Incluidas

### Security Monitoring

Recopilación y visualización continua de telemetría.

---

### Detection Engineering

Desarrollo y mantenimiento de reglas de detección.

---

### Threat Hunting

Investigación proactiva de amenazas.

---

### Incident Response

Gestión y seguimiento de incidentes.

---

### Security Automation

Automatización de procesos operativos.

---

### AI Assisted Security Operations

Asistencia mediante agentes especializados.

---

## Capacidades Excluidas

La plataforma no pretende sustituir:

- Sistemas ITSM

- Helpdesk

- Administración de Active Directory

- Gestión completa de endpoints

- Plataformas EDR comerciales

---

# 5. Capacidades Arquitectónicas

SPQR-INTELL se organiza en nueve capacidades arquitectónicas. Son responsabilidades complementarias, no etapas estrictamente secuenciales: CASTRUM proporciona la infraestructura base e IMPERIUM ejerce gobierno transversal.

---

## CASTRUM: Infraestructura Base

Proporciona la infraestructura cloud y los servicios de plataforma sobre los que se despliegan las demás capacidades.

---

## SPECULATOR: Inteligencia de Endpoints

Recopila telemetría de los endpoints administrados.

### Fuentes previstas

- Windows
- Linux
- Aplicaciones

---

## VIGILES: Detección de Red

Proporciona visibilidad y detección sobre el tráfico de red mediante sensores.

### Fuentes previstas

- Suricata
- Zeek

---

## PRAETORIUM: Security Data Platform

Recibe y centraliza telemetría para su almacenamiento, búsqueda, correlación y consulta.

### Fuentes previstas

- SPECULATOR
- VIGILES
- Cloud Providers

---

## CENTURIO: Detección

Identifica actividad sospechosa y mantiene la lógica de detección.

### Componentes

- Sigma
- Wazuh Rules
- Suricata Rules
- Zeek Scripts

---

## TRIBUNUS: Respuesta a Incidentes

Gestiona el ciclo de vida de los incidentes, incluidos los casos, las evidencias, la coordinación de la respuesta y el seguimiento. La investigación puede incluir pivoting, correlación, hunting y enriquecimiento; EXPLORATOR apoya estas actividades desde CONSILIUM, mientras TRIBUNUS conserva la responsabilidad sobre el flujo del incidente.

### Actividades

- Casos
- Evidencias
- Pivoting y correlación
- Hunting y enriquecimiento
- Contención
- Seguimiento

---

## LEGATUS: Automatización

Orquesta workflows e integraciones para apoyar la respuesta, con los controles de aprobación que correspondan.

### Actividades

- SOAR
- Integraciones
- Workflows
- Escalado

---

## CONSILIUM: Inteligencia Artificial

Proporciona soporte analítico mediante agentes especializados.

### Funciones y agentes previstos

- OPTIO: triage y priorización
- EXPLORATOR: threat hunting e investigación asistida
- ARCHITECTUS: ingeniería de detección y validación de calidad
- SCRIBA: reporting
- TABULARIUS: recuperación de conocimiento y RAG

---

## IMPERIUM: Gobierno

Aplica gobierno y controles de forma transversal a las capacidades de SPQR-INTELL, incluidos acceso, auditoría, cumplimiento y separación por tenant.

---

# 6. Arquitectura Lógica

## Flujo General

CASTRUM proporciona la infraestructura base e IMPERIUM gobierna las capacidades de forma transversal. SPECULATOR y VIGILES son fuentes independientes que convergen en PRAETORIUM. CONSILIUM asiste a las capacidades operativas; sus agentes no sustituyen las responsabilidades de CENTURIO ni TRIBUNUS.

```mermaid
flowchart TB
    Endpoints["Endpoints<br/>Windows, Linux y aplicaciones"] --> Spec["SPECULATOR"]
    Network["Tráfico de red"] --> Vig["VIGILES"]
    Cloud["Fuentes cloud"] --> Prae["PRAETORIUM"]

    Spec --> Prae
    Vig --> Prae
    Prae --> Cent["CENTURIO"]
    Cent --> Trib["TRIBUNUS"]
    Trib <--> Leg["LEGATUS"]

    subgraph Cons["CONSILIUM: Inteligencia Artificial"]
        Optio["OPTIO<br/>Triage"]
        Explorator["EXPLORATOR<br/>Hunting e investigación asistida"]
        Architectus["ARCHITECTUS<br/>Detección y QA"]
        Scriba["SCRIBA<br/>Reporting"]
        Tabularius["TABULARIUS<br/>Conocimiento y RAG"]
    end

    Prae --> Optio
    Prae --> Explorator
    Trib --> Explorator
    Cent --> Architectus
    Trib --> Scriba
    Scriba --> Reports["Informes"]
    Tabularius -.-> Optio
    Tabularius -.-> Explorator
    Tabularius -.-> Architectus
    Tabularius -.-> Scriba

    Castrum["CASTRUM<br/>Infraestructura base"]
    Imperium["IMPERIUM<br/>Gobierno transversal"]
    Castrum -.-> Spec
    Castrum -.-> Vig
    Castrum -.-> Prae
    Castrum -.-> Cent
    Castrum -.-> Trib
    Castrum -.-> Leg
    Castrum -.-> Cons
    Imperium -.-> Spec
    Imperium -.-> Vig
    Imperium -.-> Prae
    Imperium -.-> Cent
    Imperium -.-> Trib
    Imperium -.-> Leg
    Imperium -.-> Cons
```

---

# 7. Componentes Principales

## SPECULATOR (Wazuh Agent)

### Herramienta Inicial

Wazuh Agents

### Funciones

- Log Collection

- FIM

- Inventario

- Vulnerabilidades

---

## PRAETORIUM (Wazuh + OpenSearch)

### Componentes

- Wazuh

- OpenSearch

### Funciones

- Ingesta

- Correlación

- Almacenamiento

- Dashboards

---

## VIGILES (Suricata + Zeek)

### Componentes

- Suricata

- Zeek

### Funciones

- IDS

- Metadatos

- Hunting

---

## TRIBUNUS (TheHive + Cortex)

### Componentes

- TheHive

- Cortex

### Funciones

- Casos

- Evidencias

- Enriquecimiento

---

## LEGATUS (Shuffle)

### Componentes

- Shuffle

### Funciones

- Automatización

- Integraciones

- Orquestación

---

## CONSILIUM (API de modelo fundacional + LangGraph)

### Componentes

- API de modelo fundacional (proveedor y modelo pendientes)

- LangGraph

- Skills por agente

- RAG obligatorio; implementación pendiente de ADR-012 y ADR-013

### Funciones

- Triage

- Reporting

- Detección

- Hunting

---

# 8. IMPERIUM: Servicios MSSP Objetivo

## Servicio 1

Continuous Monitoring

---

## Servicio 2

Threat Hunting

---

## Servicio 3

Incident Response Assistance

---

## Servicio 4

Executive Reporting

---

## Servicio 5

AI Enhanced Security Operations

---

# 9. Roles Operativos

## SOC Analyst

Responsable de:

- Monitorización

- Investigación

- Escalado

---

## Detection Engineer

Responsable de:

- Reglas

- Casos de uso

- Cobertura ATT&CK

---

## Incident Responder

Responsable de:

- Casos

- Evidencias

- Remediación

---

## Platform Engineer

Responsable de:

- Infraestructura

- Docker

- Backups

- Actualizaciones

---
# 10. Criterios de Éxito

La arquitectura se considerará aprobada cuando:

- [ ] Los dominios funcionales estén definidos.
- [ ] Los componentes principales estén seleccionados.
- [x] La estrategia Cloud First esté aprobada.
- [ ] El proveedor cloud seleccionado esté documentado.
- [ ] La estrategia MSSP esté aprobada.
- [ ] La estrategia Cloud Agnostic esté aprobada.
- [ ] Los roles operativos estén definidos.
