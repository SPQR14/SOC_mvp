# ADR-013: CONSILIUM Embedding Model Strategy

## Estado

Pendiente

## Contexto

La arquitectura RAG necesita convertir documentos y consultas en embeddings. El modelo debe funcionar con contenido técnico, español, inglés, reglas YAML y código, y desplegarse en la plataforma cloud elegida.

## Decisión

El modelo de embeddings y su estrategia de operación no están seleccionados.

## Alternativas por Evaluar

Las referencias iniciales incluyen `bge-m3` y `nomic-embed-text`. Son candidatos de evaluación, no tecnologías aprobadas.

## Criterios de Evaluación

- Calidad de recuperación en español e inglés.
- Manejo de documentos técnicos, reglas Sigma y código.
- Requisitos de memoria, GPU/CPU, latencia y concurrencia.
- Licencia, privacidad y compatibilidad con ejecución autogestionada en AWS o GCP.
- Compatibilidad entre modelo, dimensiones de vector y base seleccionada en ADR-012.
- Reindexación y versionado del modelo.

## Consecuencias Mientras Permanezca Pendiente

- No se fija proveedor, modelo, dimensión vectorial ni configuración de producción.
- La evaluación deberá incluir un conjunto de documentos y consultas representativo del proyecto.
