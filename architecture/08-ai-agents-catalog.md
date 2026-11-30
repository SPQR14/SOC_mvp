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