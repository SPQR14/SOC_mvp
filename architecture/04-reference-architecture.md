# Arquitectura de Referencia SPQR-INTELL

> Arquitectura lógica de referencia para la plataforma.
>
> La plataforma se desplegará desde el inicio en AWS o GCP. El proveedor final está pendiente de selección; los flujos siguientes describen capacidades independientes del proveedor.

---

# Arquitectura General

```mermaid
flowchart TB

Endpoints

--> SPECULATOR

SPECULATOR

--> PRAETORIUM

NetworkTraffic

--> VIGILES

NetworkTraffic

--> VIGILES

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

--> SCRIBA

CASTRUM -.-> PRAETORIUM
IMPERIUM -.-> PRAETORIUM
IMPERIUM -.-> TRIBUNUS
IMPERIUM -.-> LEGATUS
IMPERIUM -.-> CONSILIUM
```

---

# Flujo Operativo

```text
SPECULATOR / VIGILES

↓

PRAETORIUM

↓

CENTURIO

↓

TRIBUNUS

↓

LEGATUS

↓

CONSILIUM

↓

SCRIBA
```

---

# SPECULATOR y VIGILES: Recolección de Telemetría

- SPECULATOR (Wazuh Agent)
- VIGILES (Suricata y Zeek)

---

# PRAETORIUM: Security Data Platform / SIEM

- Wazuh
- OpenSearch
- Wazuh Dashboard (única interfaz del MVP; integración con OpenSearch por validar)

---

# CENTURIO: Motor de Detección

- Sigma
- Wazuh Rules
- Suricata Rules

---

# TRIBUNUS: Incident Response

- TheHive
- Cortex

---

# LEGATUS: SOAR

- Shuffle

---

# CONSILIUM: Inteligencia Artificial

- API de modelo fundacional (proveedor y modelo pendientes)
- LangGraph
- Skills por agente
- RAG obligatorio; implementación pendiente de ADR-012 y ADR-013

---

# TABULARIUS: Gestión de Conocimiento

Fuentes:

- Blueprint
- Runbooks
- Sigma
- ATT&CK
- Casos
- Investigaciones

---

# Arquitectura IA Objetivo

```text
Knowledge Base

↓

Embeddings

↓

Vector Database

↓

RAG

↓

LLM

↓

Agentes
```