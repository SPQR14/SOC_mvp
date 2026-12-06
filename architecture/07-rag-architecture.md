# CONSILIUM: Arquitectura RAG

> Arquitectura objetivo para la capa de Retrieval Augmented Generation.

---

## Estado de Implementación

RAG es un requisito arquitectónico obligatorio según ADR-011 para los agentes que consultan conocimiento documental. Esta especificación no representa una implementación operativa. La base vectorial y el modelo de embeddings siguen pendientes por ADR-012 y ADR-013; la API y el modelo fundacional se rigen por ADR-018 y también siguen pendientes de selección.

TABULARIUS podrá iniciar su implementación operativa cuando esas decisiones estén aprobadas y se hayan validado privacidad, aislamiento por tenant, trazabilidad de fuentes y calidad de recuperación.

---

# Objetivo

Reducir alucinaciones y aumentar la calidad de las respuestas generadas por los agentes IA.

---

# Problema

Un LLM aislado:

```text
Prompt

↓

LLM

↓

Respuesta
```

puede generar errores.

---

# Solución

Utilizar RAG.

```text
Knowledge Base

↓

Embeddings

↓

Vector Store

↓

Retriever

↓

LLM

↓

Respuesta
```

---

# Fuentes de Conocimiento

## Blueprint

Arquitectura del SOC.

---

## Runbooks

Procedimientos operativos.

---

## Sigma Rules

Repositorio de detecciones.

---

## Casos Cerrados

Investigaciones históricas.

---

## MITRE ATT&CK

Threat Modeling.

---

## Obsidian

Fuente principal de conocimiento.

---

# Casos de Uso

## OPTIO (Triage)

Consultar:

- Runbooks
- ATT&CK
- Alertas similares

---

## EXPLORATOR (Hunting e investigación)

Consultar:

- Investigaciones
- Sigma
- Casos previos

---

## SCRIBA (Reporting)

Consultar:

- Casos
- Evidencias
- Procedimientos

---

## TABULARIUS (Knowledge)

Consultar:

- Toda la base documental

---

# Componentes Objetivo

## Embedding Model

Pendiente de selección.

---

## Vector Database

Alternativas:

- Chroma
- Qdrant
- Weaviate
- OpenSearch Vector Engine

---

## Modelo Fundacional

El modelo fundacional se consumirá mediante API. El proveedor, endpoint y modelo no están seleccionados; los candidatos se comparan en [Evaluación de modelos de IA](../docs/evaluations/foundation-models.md). La decisión de modelo fundacional no selecciona el modelo de embeddings ni la base vectorial.

---

# Requisitos

## Trazabilidad

Todo documento recuperado debe identificarse.

---

## Prioridad

Si existe información en la base documental se debe utilizar antes de generar una respuesta libre.