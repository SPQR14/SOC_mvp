# Justificación de Selección Tecnológica

> Justificación arquitectónica de las tecnologías seleccionadas para la plataforma SOC.
>
> Este documento responde a una pregunta fundamental:
>
> ¿Por qué se eligió una tecnología concreta frente a otras alternativas?

---

# Objetivo

Documentar las decisiones tecnológicas para:

- Evitar rediscutir decisiones ya tomadas.
- Facilitar futuras revisiones.
- Generar trazabilidad.
- Proporcionar contexto a nuevos colaboradores y asistentes IA.

---

# PRAETORIUM: SIEM

## Wazuh

### Estado

✅ Aprobado

### Alternativas Evaluadas

- Elastic Security
- Graylog
- Security Onion
- Splunk Enterprise Security

### Motivos de Selección

- Open Source.
- Amplia adopción.
- Capacidades EDR básicas.
- Integración OpenSearch.
- Excelente plataforma de aprendizaje.

### Riesgos

- Curva de aprendizaje.
- Tuning continuo.

### Revisión Futura

Evaluar Elastic Security únicamente si aparecen necesidades específicas no cubiertas por Wazuh.

---

## OpenSearch

### Estado

✅ Aprobado

### Alternativas Evaluadas

- Elasticsearch
- Graylog
- ClickHouse

### Motivos de Selección

- Open Source.
- Compatible con la ruta de datos de Wazuh; la integración de Wazuh Dashboard con la versión seleccionada debe validarse.
- Potente para hunting.
- Interfaz de PRAETORIUM mediante Wazuh Dashboard según ADR-019; OpenSearch Dashboards no se desplegará por separado en el MVP.

### Riesgos

- Consumo elevado de RAM.
- Escalado complejo.

---

## ClickHouse

### Estado

Evaluación avanzada; no forma parte del MVP inicial.

### Rol Previsto en PRAETORIUM

- Analytics.
- Data warehouse.
- Retención a largo plazo.
- Reporting MSSP.
- Análisis histórico.

Se considera una evolución futura de PRAETORIUM y un complemento analítico, no un reemplazo de OpenSearch para el MVP.

---

# VIGILES: Network Detection

## Suricata

### Estado

✅ Aprobado

### Alternativas Evaluadas

- Snort
- Security Onion NIDS

### Motivos de Selección

- Alto rendimiento.
- Amplia comunidad.
- ET Open.

---

## Zeek

### Estado

✅ Aprobado

### Alternativas Evaluadas

- Arkime
- NetworkMiner

### Motivos de Selección

- Excelente generación de contexto.
- Capacidades avanzadas de Hunting.

---

# TRIBUNUS: Incident Response

## TheHive

### Estado

✅ Aprobado

### Alternativas Evaluadas

- RTIR
- Jira
- ServiceNow

### Motivos de Selección

- Diseñado específicamente para SOC.
- Integración nativa con Cortex.

---

## Cortex

### Estado

✅ Aprobado

### Motivos de Selección

- IOC Enrichment.
- Integración Threat Intelligence.

---

# LEGATUS: SOAR

## Shuffle

### Estado

✅ Aprobado

### Alternativas Evaluadas

- StackStorm
- n8n
- Cortex XSOAR

### Motivos de Selección

- Open Source.
- Fácil despliegue.
- Excelente para laboratorios SOC.

---

# CONSILIUM: Inteligencia Artificial

## API de modelo fundacional

### Estado

La estrategia de consumir un modelo por API está aprobada por ADR-018. El proveedor, endpoint y modelo siguen pendientes.

### Candidatos de evaluación

La comparación de Gemini 4, Claude Sonnet 5.5, GPT-6.2 y Mistral Large 4, con ventajas y riesgos para SPQR-INTELL, está en [Evaluación de modelos de IA](../docs/evaluations/foundation-models.md). Ningún candidato se considera aprobado.

### Consideraciones de selección

- Calidad y trazabilidad para los casos de uso de cada agente.
- Tratamiento de datos, residencia, retención, entrenamiento y subprocesadores del endpoint.
- Disponibilidad, latencia, cuotas y costo por caso.
- Portabilidad de skills, llamadas a herramientas y contratos de salida.
- Cumplimiento de LFPDPPP y requisitos contractuales de los clientes antes de enviar datos reales.

---

## LangGraph

### Estado

✅ Aprobado

### Alternativas Evaluadas

- LangChain puro
- CrewAI
- AutoGen

### Motivos de Selección

- Mejor trazabilidad.
- Arquitectura multiagente.

---

# IMPERIUM: Gestión Documental

## Obsidian

### Estado

✅ Aprobado

### Alternativas Evaluadas

- Notion
- Confluence
- Wiki.js

### Motivos de Selección

- Markdown.
- Mermaid.
- Git Friendly.

---

# Criterios para Sustitución de Herramientas

Una herramienta solo podrá sustituirse si:

- Existe un beneficio claramente demostrable.
- Se documentan los trade-offs.
- Se actualizan los ADR correspondientes.
- Se valida el impacto sobre el stack completo.