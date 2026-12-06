# CONSILIUM: Catálogo de Agentes IA

> Inventario oficial de agentes IA de la plataforma.

---

# Objetivo

Definir responsabilidades y límites de cada agente.

---

# OPTIO: Triage

## Responsabilidad

Clasificación de alertas.

---

## Funciones

- Resumen de eventos
- Priorización
- Clasificación ATT&CK

---

## Fuentes

- OpenSearch
- Wazuh
- ATT&CK

---

# EXPLORATOR: Hunting e Investigación

## Responsabilidad

Asistir investigaciones de incidentes y threat hunting.

---

## Funciones

- Crear hipótesis
- Generar consultas
- Correlacionar eventos

---

## Fuentes

- OpenSearch
- Zeek
- Suricata

---

# ARCHITECTUS: Ingeniería de Detección y QA

## Responsabilidad

Detection Engineering.

---

## Funciones

- Generar Sigma
- Generar reglas Suricata
- Generar reglas Wazuh
- Revisar reglas y detectar errores o redundancias

---

## Fuentes

- ATT&CK
- Sigma
- Casos

---

# SCRIBA: Reporting

## Responsabilidad

Generación documental.

---

## Funciones

- Informes técnicos
- Informes ejecutivos
- Postmortem

---

# TABULARIUS: Gestión de Conocimiento

## Responsabilidad

Recuperación de conocimiento.

---

## Funciones

- Consultar documentación
- Consultar runbooks
- Consultar playbooks

---

# Restricciones Globales

## No permitido

- Acciones destructivas
- Modificación automática de infraestructura
- Eliminación de evidencias

---

## Requiere aprobación

- Contención
- Respuesta
- Cambios en producción

---

# Roadmap

## Fase 1

TABULARIUS

### Condiciones de entrada y liberación

La Fase 1 no debe iniciar la implementación operativa de TABULARIUS hasta cumplir estos prerrequisitos:

- ADR-012 aprueba la base vectorial.
- ADR-013 aprueba el modelo y la estrategia de embeddings.
- Se selecciona el proveedor, endpoint y modelo de API fundacional bajo ADR-018, y se aprueban las condiciones de tratamiento de datos.
- Las pruebas verifican recuperación con fuentes citables, aislamiento por tenant y calidad sobre documentación técnica representativa.

Hasta entonces, el trabajo de TABULARIUS se limita a diseño y evaluación; no se presenta RAG como implementado ni disponible en producción.

---

## Fase 2

OPTIO

---

## Fase 3

SCRIBA

---

## Fase 4

EXPLORATOR

---

## Fase 5

ARCHITECTUS