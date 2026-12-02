# ADR-010: CONSILIUM Multi-Agent Architecture

## Estado

Accepted

## Contexto

CONSILIUM requiere separar responsabilidades de IA para apoyar funciones de triage, hunting, ingeniería de detección, reporting y recuperación de conocimiento, con trazabilidad y límites operativos.

## Decisión

Adoptar una arquitectura multiagente orquestada inicialmente con LangGraph. Las responsabilidades funcionales se alinean con los agentes oficiales:

- OPTIO: triage y priorización.
- EXPLORATOR: threat hunting.
- ARCHITECTUS: ingeniería de detección.
- SCRIBA: reporting.
- TABULARIUS: conocimiento y RAG.

## Consecuencias

- Cada agente debe tener un propósito, fuentes autorizadas y límites definidos.
- Los agentes no ejecutarán acciones destructivas ni modificarán producción sin aprobación humana.
- Las consultas y recomendaciones deberán ser trazables y evaluables.
- Persistencia de estado, interfaces de herramientas, contratos de salida y mecanismos de aprobación requieren decisiones de implementación posteriores.

## Alternativas Consideradas

- LangChain sin orquestación de grafos
- CrewAI
- AutoGen
