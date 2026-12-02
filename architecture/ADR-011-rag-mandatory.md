# ADR-011: CONSILIUM RAG Mandatory

## Estado

Accepted

## Contexto

Un LLM sin contexto documental puede producir respuestas no sustentadas. CONSILIUM debe usar conocimiento operativo y técnico de SPQR-INTELL para reducir alucinaciones y proporcionar trazabilidad.

## Decisión

RAG será una capacidad obligatoria para los agentes que consulten conocimiento documental. Antes de generar recomendaciones basadas en conocimiento interno, deberán recuperar fuentes pertinentes e identificar los documentos utilizados.

Fuentes previstas:

- Blueprint y arquitectura
- Runbooks y procedimientos
- Detecciones Sigma
- MITRE ATT&CK
- Casos cerrados e investigaciones históricas
- Documentación de Obsidian

## Consecuencias

- Las respuestas relevantes deberán indicar sus fuentes y limitarse al contexto autorizado.
- El aislamiento multi-tenant deberá aplicarse en el mecanismo de recuperación, no depender únicamente de instrucciones en el prompt.
- La base vectorial, el modelo de embeddings, el chunking y la persistencia siguen pendientes en ADR-012 y ADR-013.
