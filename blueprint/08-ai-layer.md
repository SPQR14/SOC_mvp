# CONSILIUM: Inteligencia Artificial
Este documento define la arquitectura, principios, capacidades y roadmap de la capa de Inteligencia Artificial de la plataforma SOC.
CONSILIUM constituye una capacidad transversal cuyo objetivo es aumentar la productividad operativa, reducir tiempos de análisis y convertir conocimiento técnico en capacidades escalables para una futura plataforma MSSP.

Las propuestas de implementación que aún no son decisiones aprobadas se mantienen separadas del contenido normativo en la sección **22. Evaluaciones pendientes**.

--------------------------------------------------------------------------------

### 1. Objetivo
#### Propósito
Incorporar capacidades de Inteligencia Artificial que permitan asistir y potenciar las operaciones de seguridad sin sustituir el criterio humano.
La IA deberá:
*  Reducir carga operativa.
*  Acelerar investigaciones.
*  Estandarizar análisis.
*  Transferir conocimiento.
*  Mejorar detecciones.
*  Facilitar escalabilidad MSSP.

--------------------------------------------------------------------------------

#### Principio Fundamental
La IA será un asistente operativo.
No tendrá autoridad para ejecutar acciones destructivas sin validación humana.

--------------------------------------------------------------------------------

### 2. Principios de Diseño
#### Human Oversight
Todo resultado generado por IA puede ser revisado, corregido o descartado por un analista.

--------------------------------------------------------------------------------

#### Explainability
Toda conclusión relevante debe incluir:
*  Evidencias utilizadas.
*  Razonamiento.
*  Fuentes consultadas.
*  Nivel de confianza.

--------------------------------------------------------------------------------

#### Security by Design
La IA deberá tratar toda entrada como potencialmente hostil.

--------------------------------------------------------------------------------

#### Privacy First
Los datos sensibles deberán permanecer dentro de la plataforma siempre que sea posible.

--------------------------------------------------------------------------------

#### Vendor Agnostic
La plataforma permitirá sustituir modelos sin rediseñar la arquitectura.

--------------------------------------------------------------------------------

### 3. Arquitectura General
```mermaid

flowchart TB

Telemetry

--> OpenSearch

OpenSearch

--> AIOrchestrator

TheHive

--> AIOrchestrator

Cortex

--> AIOrchestrator

AIOrchestrator

--> TriageAgent

AIOrchestrator

--> HuntingAgent

AIOrchestrator

--> DetectionAgent

AIOrchestrator

--> ReportingAgent

AIOrchestrator

--> Analyst


```
--------------------------------------------------------------------------------

### 4. Arquitectura Técnica
#### Capa de Orquestación
Responsable de:
*  Coordinar agentes.
*  Gestionar contexto.
*  Controlar flujos.
*  Integrar herramientas.

--------------------------------------------------------------------------------

#### Framework Inicial
Evaluar:
*  LangGraph
*  LangChain

--------------------------------------------------------------------------------

#### Decisión Inicial
LangGraph.

--------------------------------------------------------------------------------

##### Razones
*  Workflows complejos.
*  Multiagente.
*  Trazabilidad.
*  Escalabilidad futura.

--------------------------------------------------------------------------------

### 5. Modelo Fundacional mediante API

CONSILIUM consumirá un modelo fundacional mediante API. No se implementará Ollama ni inferencia local. El proveedor, endpoint, modelo y versión siguen pendientes según ADR-018.

#### Skills por Agente

Las skills se definirán en la aplicación e incluirán propósito, instrucciones, herramientas permitidas, fuentes de datos autorizadas, formato de entrada y salida, controles de aprobación y pruebas. Los permisos se harán cumplir fuera del modelo.

#### Capacidades por Evaluar

- OPTIO: triage, clasificación y priorización.
- EXPLORATOR: análisis de evidencia, investigación y generación de consultas.
- ARCHITECTUS: generación y revisión de reglas de detección.
- SCRIBA: reportes y explicaciones técnicas.
- TABULARIUS: consulta de conocimiento mediante RAG, una vez resueltas las decisiones de almacenamiento vectorial y embeddings.

Los modelos candidatos y sus ventajas y desventajas para SPQR-INTELL están en [Evaluación de modelos de IA](../docs/evaluations/foundation-models.md). Gemini 4 es candidato preferente a evaluar si se selecciona GCP; no está aprobado.

--------------------------------------------------------------------------------

### 6. Casos de Uso Iniciales
#### Triage de Alertas
Entrada:
```text

Alerta

Logs

Artefactos


```

--------------------------------------------------------------------------------

Salida:
```text

Resumen

Severidad

MITRE

Impacto

Recomendaciones


```

--------------------------------------------------------------------------------

#### Asistencia a Hunting
Entrada:
```text

Pregunta en lenguaje natural


```

--------------------------------------------------------------------------------

Salida:
```text

Consulta OpenSearch

Hipótesis

Técnicas ATT&CK


```

--------------------------------------------------------------------------------

#### Generación de Detecciones
Entrada:
```text

Descripción de amenaza


```

--------------------------------------------------------------------------------

Salida:
```text

Sigma

Wazuh

Suricata

Zeek


```

--------------------------------------------------------------------------------

#### Generación de Informes
Entrada:
```text

Caso TheHive


```

--------------------------------------------------------------------------------

Salida:
```text

Informe Ejecutivo

Informe Técnico


```

--------------------------------------------------------------------------------

### 7. Arquitectura Multiagente
#### Objetivo
Separar responsabilidades.

--------------------------------------------------------------------------------

#### Agente 1
##### OPTIO (Triage Agent)
Responsable de:
*  Resumir alertas.
*  Proponer severidad.
*  Correlacionar contexto.

--------------------------------------------------------------------------------

#### Agente 2
##### EXPLORATOR (Threat Hunter Agent)
Responsable de:
*  Generar hipótesis.
*  Crear consultas.
*  Buscar anomalías.

--------------------------------------------------------------------------------

#### Agente 3
##### ARCHITECTUS (Detection Engineer Agent)
Responsable de:
*  Crear reglas.
*  Mapear ATT&CK.
*  Proponer mejoras.

--------------------------------------------------------------------------------

#### Agente 4
##### SCRIBA (Reporting Agent)
Responsable de:
*  Informes técnicos.
*  Informes ejecutivos.
*  Resúmenes para clientes.

--------------------------------------------------------------------------------

#### Agente 5
##### TABULARIUS (Knowledge Agent)
Responsable de:
*  Consultar documentación.
*  Mantener consistencia.
*  Recuperar procedimientos.

--------------------------------------------------------------------------------

### 8. Knowledge Base
#### Objetivo
Permitir que los agentes trabajen con conocimiento propio.

--------------------------------------------------------------------------------

#### Fuentes
##### Blueprint
Documentación de arquitectura.

--------------------------------------------------------------------------------

##### Runbooks
Procedimientos operativos.

--------------------------------------------------------------------------------

##### Detecciones
Repositorio Sigma.

--------------------------------------------------------------------------------

##### Casos
Investigaciones históricas.

--------------------------------------------------------------------------------

##### MITRE ATT&CK
Referencia operativa.

--------------------------------------------------------------------------------

### 9. RAG (Retrieval Augmented Generation)
#### Objetivo
Reducir alucinaciones.

--------------------------------------------------------------------------------

#### Estrategia
Los agentes deberán consultar:
```text

Documentación

Runbooks

Detecciones

Casos cerrados


```
antes de generar respuestas.

--------------------------------------------------------------------------------

#### Ventajas
*  Consistencia.
*  Precisión.
*  Trazabilidad.

--------------------------------------------------------------------------------

### 10. Integración con PRAETORIUM
Los agentes podrán consultar:
*  Eventos.
*  Alertas.
*  Índices.
*  Dashboards.

--------------------------------------------------------------------------------

#### Casos de Uso
##### Resumen de Incidente

--------------------------------------------------------------------------------

##### Búsqueda Asistida

--------------------------------------------------------------------------------

##### Correlación

--------------------------------------------------------------------------------

### 11. Integración con VIGILES
Los agentes podrán analizar:
*  DNS.
*  HTTP.
*  TLS.
*  Flujos de red.

--------------------------------------------------------------------------------

#### Objetivo
Mejorar capacidades de hunting.

--------------------------------------------------------------------------------

### 12. Integración con TRIBUNUS
#### Triage
Clasificación inicial.

--------------------------------------------------------------------------------

#### Investigación
Generación de hipótesis.

--------------------------------------------------------------------------------

#### Timeline
Reconstrucción automática.

--------------------------------------------------------------------------------

#### Reporting
Redacción de informes.

--------------------------------------------------------------------------------

### 13. Integración con LEGATUS
CONSILIUM podrá:
*  Activar workflows.
*  Recomendar acciones.
*  Enriquecer casos.

--------------------------------------------------------------------------------

#### Restricción
No podrá ejecutar acciones críticas sin aprobación.

--------------------------------------------------------------------------------

### 14. Memoria Operativa
#### Objetivo
Conservar contexto.

--------------------------------------------------------------------------------

#### Memoria a Corto Plazo
Contexto de investigación activa.

--------------------------------------------------------------------------------

#### Memoria a Largo Plazo
Base de conocimiento histórica.

--------------------------------------------------------------------------------

### 15. Seguridad
#### Aislamiento
Los modelos se ejecutarán en infraestructura controlada.

--------------------------------------------------------------------------------

#### Datos Sensibles
Revisar:
*  Logs.
*  Credenciales.
*  Datos personales.

--------------------------------------------------------------------------------

#### Principio
Mínima exposición necesaria.

--------------------------------------------------------------------------------

### 16. Evaluación de Agentes
#### Precisión
Calidad de respuestas.

--------------------------------------------------------------------------------

#### Consistencia
Resultados repetibles.

--------------------------------------------------------------------------------

#### Velocidad
Tiempo de respuesta.

--------------------------------------------------------------------------------

#### Utilidad
Valor para analistas.

--------------------------------------------------------------------------------

### 17. Riesgos
#### Riesgo
Alucinaciones.

--------------------------------------------------------------------------------

##### Mitigación
RAG.

--------------------------------------------------------------------------------

#### Riesgo
Sobreconfianza.

--------------------------------------------------------------------------------

##### Mitigación
Human Oversight.

--------------------------------------------------------------------------------

#### Riesgo
Datos sensibles.

--------------------------------------------------------------------------------

##### Mitigación
Filtrado y clasificación.

--------------------------------------------------------------------------------

#### Riesgo
Dependencia excesiva.

--------------------------------------------------------------------------------

##### Mitigación
Procesos documentados.

--------------------------------------------------------------------------------

### 18. Roadmap de Madurez
#### Nivel 1
Asistente Conversacional.

--------------------------------------------------------------------------------

#### Nivel 2
Triage Asistido.

--------------------------------------------------------------------------------

#### Nivel 3
Hunting Asistido.

--------------------------------------------------------------------------------

#### Nivel 4
Detection Engineering Asistido.

--------------------------------------------------------------------------------

#### Nivel 5
Multi-Agent Collaboration.

--------------------------------------------------------------------------------

#### Nivel 6
SOC Semi-Autónomo.

--------------------------------------------------------------------------------

### 19. KPIs
#### Productividad
Tiempo ahorrado por analista.

--------------------------------------------------------------------------------

#### Calidad
Precisión de recomendaciones.

--------------------------------------------------------------------------------

#### Detección
Reglas propuestas útiles.

--------------------------------------------------------------------------------

#### Reporting
Tiempo de generación de informes.

--------------------------------------------------------------------------------

#### Uso
Consultas realizadas por agentes.

--------------------------------------------------------------------------------

### 20. IMPERIUM: MSSP Readiness
#### Objetivo
Permitir operaciones multi-tenant.

--------------------------------------------------------------------------------

#### Requisitos
*  Separación lógica.
*  Contextos aislados.
*  Documentación por cliente.
*  Reporting independiente.

--------------------------------------------------------------------------------

#### Principio
Un agente nunca debe mezclar información entre tenants.

--------------------------------------------------------------------------------

### 21. Criterios de Aceptación
CONSILIUM se considerará implementado cuando:
*  [ ] Se haya seleccionado y aprobado el proveedor, endpoint y modelo de API, y se validen las condiciones de tratamiento de datos.
*  [ ] Exista arquitectura multiagente.
*  [ ] Exista RAG operativo para los agentes que consulten conocimiento documental, con ADR-012 y ADR-013 aprobadas.
*  [ ] Exista integración con PRAETORIUM.
*  [ ] Exista integración con IR.
*  [ ] Exista integración con LEGATUS.
*  [ ] Exista base de conocimiento.
*  [ ] Existan métricas de evaluación.
*  [ ] Exista modelo de seguridad.
*  [ ] Exista aislamiento multi-tenant.
*  [ ] Existan agentes de triage, hunting, reporting y detección.

--------------------------------------------------------------------------------

### 22. Evaluaciones pendientes

Los siguientes puntos provienen de anotaciones editoriales. Se conservan como propuestas para evaluación, no como requisitos aprobados ni decisiones de tecnología. Cualquier adopción debe pasar por los procesos de arquitectura, seguridad y privacidad correspondientes.

| Tema | Propuesta por evaluar |
|---|---|
| Manejo de entradas hostiles | Los logs de endpoints y red pueden contener instrucciones maliciosas dirigidas al modelo. Evaluar sanitización estructural, separación explícita entre instrucciones y datos, delimitación de entradas (por ejemplo, XML o JSON) y validación de salidas antes de procesar telemetría externa. |
| Flujo multiagente | Evaluar si el flujo unidireccional del diagrama debe evolucionar a un ciclo de uso de herramientas en el que los agentes consulten OpenSearch, Cortex y TheHive de forma iterativa, validen hallazgos y compartan estado antes de entregar resultados al analista. ReAct, Tool-Use y LangGraph State son referencias por evaluar, no decisiones adicionales. |
| Integración de herramientas | Comparar MCP con interfaces de tool-calling tipadas mediante Pydantic o JSON Schema; evaluar permisos limitados por agente y dominio. Ningún estándar adicional está aprobado por esta anotación. |
| Supervisión humana | Evaluar checkpointers persistentes y `interrupt_before` de LangGraph para pausar acciones críticas y facilitar la aprobación humana. No implica autorización para que agentes ejecuten contención sin los controles definidos. |
| Consultas de EXPLORATOR | Evaluar validación de sintaxis y campos, límites de tiempo y costo, y aislamiento de las consultas generadas para OpenSearch. Un validador o sandbox es una propuesta de control; no se ha seleccionado una implementación. |
| Contrato de cada agente | Definir y evaluar persona/metodología, herramientas autorizadas (solo lectura o escritura), formato estructurado de salida —por ejemplo, JSON— y criterios para escalar al supervisor. |
| QA de detecciones | Evaluar si ARCHITECTUS debe integrar parte de la validación de CENTURIO, por ejemplo, con `sigma-cli` y pruebas contra logs benignos. No se asigna esta responsabilidad como decisión aprobada. |
| Tecnología RAG | Comparar Qdrant, pgvector y k-NN de OpenSearch como posibles motores vectoriales; evaluar modelos de embeddings como `bge-m3` o `nomic-embed-text`, así como chunking para reglas Sigma en YAML y código. Ninguna tecnología de la lista está seleccionada. |
| Persistencia de memoria | Evaluar estado de sesión de LangGraph asociado a `Case ID`, con Redis o PostgreSQL como opciones para memoria de corto plazo, y almacenamiento vectorial con metadatos de tenant y fecha para memoria de largo plazo. El diseño de persistencia sigue pendiente. |
| Minimización y redacción | Evaluar el enmascaramiento de datos personales y secretos antes de enviar contexto al modelo o registrar prompts. Microsoft Presidio es un ejemplo no aprobado; el control debe contemplar el tratamiento de datos definido para el proveedor de modelo. |
| Aislamiento de RAG por tenant | Evaluar filtros de metadatos y separación de colecciones o espacios por tenant, con el `tenant_id` derivado de una identidad autenticada y no solo de instrucciones en el prompt. La tecnología de recuperación sigue pendiente. |