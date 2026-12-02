# TRIBUNUS / LEGATUS: Estrategia de Threat Intelligence

> Estrategia de integración de Threat Intelligence dentro del SOC.

---

# Objetivo

Mejorar:

- Detección
- Hunting
- Investigación
- Respuesta

mediante fuentes externas de inteligencia.

---

# Fuentes Iniciales

## AlienVault OTX

Estado:

✅ Aprobado

---

## AbuseIPDB

Estado:

✅ Aprobado

---

## URLHaus

Estado:

✅ Aprobado

---

## VirusTotal

Estado:

✅ Aprobado

---

## Shodan

Estado:

✅ Aprobado

---

# Integración Actual

```text
Threat Intel

↓

Cortex

↓

TheHive

↓

Analista
```

---

# Casos de Uso

## IOC Enrichment

Entrada:

- IP
- Dominio
- Hash

Salida:

- Reputación
- Contexto

---

## Alert Enrichment

Enriquecer alertas antes de crear casos.

---

## Hunting

Búsqueda proactiva basada en IOC.

---

# Integración con CONSILIUM

Los agentes podrán consultar información de TI antes de generar recomendaciones.

---

# Evolución Futura

## MISP

Estado:

Evaluación

---

## OpenCTI

Estado:

Evaluación

---

# Requisitos

## Calidad

La información debe validarse.

---

## Auditoría

Toda consulta relevante debe registrarse.

---

## MSSP

Se deberá evitar compartir inteligencia específica entre tenants cuando exista riesgo de exposición.

---

# Roadmap

## Fase 1

OTX + Cortex

---

## Fase 2

VirusTotal + Cortex

---

## Fase 3

Threat Hunting asistido

---

## Fase 4

MISP

---

## Fase 5

OpenCTI