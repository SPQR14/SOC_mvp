# CONSILIUM: Arquitectura RAG

> Arquitectura objetivo para la capa de Retrieval Augmented Generation.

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

## LLM

- Qwen
- Llama

---

# Requisitos

## Trazabilidad

Todo documento recuperado debe identificarse.

---

## Prioridad

Si existe información en la base documental se debe utilizar antes de generar una respuesta libre.