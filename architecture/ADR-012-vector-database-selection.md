# ADR-012: CONSILIUM / TABULARIUS Vector Database Selection

## Estado

Pendiente

## Contexto

ADR-011 establece RAG como requisito. La plataforma necesita almacenar y recuperar embeddings de documentación, runbooks, detecciones y casos, con filtros de tenant para la futura operación MSSP.

## Decisión

La selección de la base vectorial no está tomada. Se evaluarán las alternativas y se registrarán resultados antes de aprobar una implementación.

## Alternativas por Evaluar

- Chroma
- Qdrant
- Weaviate
- OpenSearch Vector Engine

## Criterios de Evaluación

- Despliegue y operación en AWS y GCP.
- Filtrado obligatorio por `tenant_id` y control de acceso.
- Integración con OpenSearch y la arquitectura RAG existente.
- Rendimiento, escalabilidad, disponibilidad y recuperación.
- Costos de cómputo y almacenamiento.
- Facilidad de respaldo, actualización y migración.

## Consecuencias Mientras Permanezca Pendiente

- No se declara una base vectorial aprobada.
- El diseño RAG puede avanzar de forma independiente, pero la implementación productiva de recuperación vectorial espera esta decisión.
