# PRAETORIUM: SIEM

> Este documento define la arquitectura, responsabilidades, requisitos y criterios operativos de PRAETORIUM.

>

> PRAETORIUM constituye el núcleo de datos de seguridad y es responsable de la recopilación, normalización, almacenamiento, correlación y consulta de eventos.

---

# 1. Objetivo

## Propósito

Centralizar la telemetría de seguridad procedente de múltiples fuentes y proporcionar capacidades de:

- Monitorización

- Correlación

- Detección

- Investigación

- Búsqueda histórica

---

## Alcance

PRAETORIUM deberá:

- Recibir eventos de múltiples orígenes.

- Retener eventos históricos.

- Facilitar búsquedas.

- Alimentar motores de detección.

- Servir datos a investigación e IR.

---

# 2. Componentes Principales

PRAETORIUM se compone de:

```text

Wazuh Manager

OpenSearch

Wazuh Dashboard

```

Los agentes Wazuh pertenecen a los activos de SPECULATOR y, para la ruta de telemetría de VIGILES, al host de los sensores. No son componentes internos de PRAETORIUM: recolectan los logs locales seleccionados y los envían al Wazuh Manager.

---

# 3. Arquitectura General

```mermaid

flowchart LR
    Endpoints["Windows y Linux"] --> EndpointAgent["Wazuh Agent<br/>SPECULATOR"]
    EndpointAgent --> Manager["Wazuh Manager"]

    SuricataLogs["Suricata EVE JSON"] --> SensorAgent["Wazuh Agent<br/>en sensor VIGILES"]
    ZeekLogs["Zeek logs<br/>formato compatible por validar"] --> SensorAgent
    SensorAgent --> Manager

    Manager --> OpenSearch["OpenSearch"]
    WazuhDashboard["Wazuh Dashboard<br/>interfaz única del MVP"] <-->|consultas y visualización| OpenSearch
    OpenSearch --> Hunting["Threat Hunting"]
    OpenSearch --> IR["Incident Response"]

```

La recolección de logs de Suricata y Zeek mediante el agente del sensor es la ruta recomendada para el MVP, sujeta a una prueba de integración. Deben validarse formatos, decodificación, reglas, volumen y retención; no se asume que todos los logs crudos queden indexados automáticamente en OpenSearch.

---

# 4. Responsabilidades por Componente

## Wazuh Manager

Responsable de:

- Recepción de eventos

- Correlación

- FIM

- Reglas

- Vulnerability Detection

---

## OpenSearch

Responsable de:

- Indexación

- Retención

- Búsquedas

- Proveer datos de PRAETORIUM a Wazuh Dashboard

---

## Wazuh Dashboard

Responsable de:

- Visualización

- Análisis

- Operación SOC

Será la única interfaz de PRAETORIUM en el MVP; OpenSearch Dashboards no se desplegará por separado. La compatibilidad de Wazuh Dashboard con el OpenSearch seleccionado debe validarse con las versiones, autenticación y API del entorno antes de producción. La documentación oficial de Wazuh describe Wazuh Indexer como parte del stack central; cualquier cambio de backend requiere una decisión arquitectónica explícita.

---

## Agentes

Responsables de:

- Recopilación de eventos

- Inventario

- Integridad de archivos

- Vulnerabilidades

---

# 5. Fuentes de Datos Iniciales

## Windows

Origen principal:

```text

Windows Event Logs

```

---

Fuentes recomendadas:

```text

Security

System

Application

Sysmon

```

---

## Linux

Fuentes recomendadas:

```text

Syslog

Auth.log

Auditd

Journald

```

---

## Suricata

Eventos:

```text

Alert

DNS

HTTP

TLS

Flow

```

---

## Zeek

Eventos:

```text

conn.log

dns.log

ssl.log

http.log

```

---

# 6. Modelo de Datos

## Principios

Los eventos deben:

- Ser normalizados.

- Ser buscables.

- Ser enriquecibles.

- Poder correlacionarse.

---

## Campos Obligatorios

Todo evento debe contener:

```text

Timestamp

Source

Hostname

Event Type

Severity

```

---

## Campos Deseables

```text

Username

IP

Process

Hash

Protocol

MITRE Technique

```

---

# 7. Estrategia de Retención

La retención de telemetría es de **365 días totales desde la ingesta**. Los periodos son tramos de un mismo ciclo, no duraciones que se suman:

| Tiempo desde la ingesta | Nivel de almacenamiento | Duración |
|---|---|---:|
| Días 1–90 | Hot / online | 90 días |
| Días 91–180 | Warm | 90 días |
| Días 181–365 | Archive | 185 días |

Al concluir el día 365, los datos se eliminan salvo que un contrato, requisito aplicable o retención legal documentada requiera conservarlos por más tiempo. Consultar [Privacidad y Protección de Datos](../architecture/06-privacy-and-data-protection.md).

Este ciclo es una línea base de diseño y dimensionamiento, no un mínimo legal universal. La retención aprobada para cada tenant debe considerar la LFPDPPP y, cuando corresponda, GDPR u otras leyes aplicables, además de la finalidad y el contrato.

---

## Ajuste Futuro

La retención deberá adaptarse a:

- Cliente

- Cumplimiento

- Costes

---

# 8. Estrategia de Indexación

## Índices Iniciales

```text

windows-*

linux-*

suricata-*

zeek-*

wazuh-alerts-*

```

---

## Objetivo

Facilitar:

- Búsquedas rápidas

- Gestión de ciclo de vida

- Multi-tenancy futuro

---

# 9. Dashboards Iniciales en Wazuh Dashboard

## Executive Overview

Indicadores:

- Eventos diarios

- Alertas críticas

- Casos abiertos

---

## Endpoint Security

Indicadores:

- Hosts activos

- Vulnerabilidades

- FIM

---

## Network Security

Indicadores:

- DNS

- HTTP

- TLS

- IDS

---

## Threat Hunting

Indicadores:

- PowerShell

- SSH

- Procesos sospechosos

- Conexiones externas

---

# 10. Preparación para MSSP

## Requisito

La arquitectura debe permitir:

```text

Cliente A

Cliente B

Cliente C

```

sin rediseños significativos.

---

## Estrategia Inicial

Utilizar:

```text

Tags

Campos tenant_id

Separación lógica

```

---

## Estrategia Futura

Evaluar:

```text

Índices por cliente

Roles por cliente

Vistas y dashboards por cliente en Wazuh Dashboard (sujeto a validar separación de acceso)

```

---

# 11. Integración con CENTURIO

PRAETORIUM alimenta:

```text

Sigma

Wazuh Rules

Suricata Rules

Zeek Scripts

```

---

## Salida

Alertas enriquecidas.

---

# 12. Integración con TRIBUNUS

PRAETORIUM proporciona:

```text

Alertas

Contexto

Eventos históricos

Artefactos

```

a:

```text

TheHive

Cortex

```

---

# 13. Integración con CONSILIUM

PRAETORIUM será la principal fuente de datos para:

## OPTIO (Triage Agent)

---

## EXPLORATOR (Threat Hunting Agent)

---

## SCRIBA (Reporting Agent)

---

## ARCHITECTUS (Detection Engineer Agent)

---

# 14. Hardening

## Wazuh

Aplicar:

- Usuarios dedicados

- TLS

- Segmentación de red

---

## OpenSearch

Aplicar:

- TLS

- Autenticación

- Acceso restringido

---

## Dashboard

Aplicar:

- HTTPS

- MFA si es posible

- RBAC

---

# 15. Observabilidad

Monitorizar:

## Infraestructura

- CPU

- RAM

- Disco

---

## Aplicación

- Eventos por segundo

- Alertas por hora

- Índices

- Latencia

---

# 16. Riesgos

## Riesgo 1

Falta de almacenamiento.

---

Mitigación:

- ILM

- Archiving

---

## Riesgo 2

Exceso de alertas.

---

Mitigación:

- Afinado de reglas

- Casos de uso

---

## Riesgo 3

Falsos positivos.

---

Mitigación:

- Baselines

- Tuning continuo

---

# 17. KPIs

## Operación

MTTD

---

## Calidad

False Positive Rate

---

## Cobertura

MITRE Coverage

---

## Plataforma

Eventos por segundo

---

# 18. Criterios de Aceptación

PRAETORIUM se considerará completado cuando:

- [ ] Wazuh operativo.

- [ ] OpenSearch operativo.

- [ ] Wazuh Dashboard funcional e integrado con las versiones seleccionadas de Wazuh y OpenSearch.

- [ ] Eventos Windows visibles.

- [ ] Eventos Linux visibles.

- [ ] Eventos Suricata visibles.

- [ ] Eventos Zeek visibles.

- [ ] Búsquedas funcionales.

- [ ] Retención definida.

- [ ] Hardening aplicado.

---
