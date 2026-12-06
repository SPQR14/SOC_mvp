# VIGILES: Network Detection

> Este documento define la arquitectura, responsabilidades, requisitos técnicos y criterios operativos de VIGILES, la capacidad de Network Detection and Response (NDR) de la plataforma SOC.

>

> Su objetivo es proporcionar visibilidad de red independiente de los endpoints, permitiendo detectar actividad maliciosa, reconstruir comunicaciones y habilitar capacidades avanzadas de Threat Hunting.

---

# 1. Objetivo

## Propósito

La capa de Network Detection proporciona visibilidad sobre las comunicaciones de red de los activos monitorizados.

Complementa la telemetría obtenida por:

- Wazuh

- Sysmon

- Logs de Sistema

- Aplicaciones

y permite detectar comportamientos que podrían pasar desapercibidos a nivel de endpoint.

---

## Capacidades Principales

- Detección basada en firmas.

- Análisis de metadatos.

- Reconstrucción de actividad.

- Threat Hunting.

- Investigación forense.

- Detección de C2.

- Detección de movimientos laterales.

---

# 2. Principios Arquitectónicos

## Sensor First

Toda la telemetría de red debe originarse en sensores dedicados.

---

## Full Visibility

Siempre que sea posible, capturar:

- DNS

- HTTP

- HTTPS

- SSH

- SMB

- RDP

- LDAP

- Kerberos

---

## Metadata First

Priorizar metadatos sobre captura completa de paquetes.

Motivos:

- Menor almacenamiento.

- Mayor escalabilidad.

- Más útil para hunting.

---

## Portabilidad entre Proveedores

La primera plataforma operada por SPQR-INTELL debe poder desplegarse en AWS o GCP y evitar dependencias propietarias críticas cuando exista una alternativa viable. Los sensores se ubicarán donde puedan observar el tráfico de red de los activos monitoreados; un laboratorio local podrá utilizarse para pruebas, pero no será el entorno inicial de producción. Se evalúa por separado una futura oferta on-premise para clientes con restricciones de nube; su topología de sensores no está definida. Si la visibilidad cloud requiere una capacidad específica del proveedor, su dependencia, cobertura, costo y alternativas deberán documentarse antes de adoptarla.

---

# 3. Componentes de VIGILES

VIGILES estará compuesto por dos sensores principales.

---

## Suricata

Responsable de:

- IDS

- Detección basada en firmas

- Alertas de red

- Threat Intelligence Matching

---

## Zeek

Responsable de:

- Metadatos

- Análisis de protocolos

- Threat Hunting

- Contexto de investigación

---

# 4. Arquitectura General

```mermaid

flowchart LR
    NET["Network Traffic"] --> S["Suricata"]
    NET --> Z["Zeek"]
    S --> Agent["Wazuh Agent<br/>en sensor VIGILES"]
    Z --> Agent
    Agent --> Manager["Wazuh Manager<br/>PRAETORIUM"]
    Manager --> O["OpenSearch"]
    O --> W["Dashboards"]
    O --> T["Threat Hunting"]
    O --> H["TheHive<br/>TRIBUNUS"]

```

---

# 5. Topologías de Captura

## Topología de Laboratorio (Desarrollo y Pruebas)

Esta topología sirve para validar la captura en laboratorio. No representa el entorno inicial de producción de SPQR-INTELL, que será cloud-first; los sensores de esa modalidad deberán desplegarse donde tengan visibilidad sobre el tráfico de los activos monitoreados. La topología para una eventual instalación on-premise en infraestructura del cliente está pendiente de evaluación.

```mermaid

flowchart TB

LAN

-->

MirrorPort

-->

Sensor

Sensor --> Suricata

Sensor --> Zeek

```

---

## Captura en Redes Físicas (cuando aplique)

En laboratorios y redes físicas de clientes, la captura puede apoyarse en SPAN o TAP cuando exista acceso autorizado al equipo de red y la topología lo permita. Estas opciones no representan la topología predeterminada de producción cloud.

SPAN puede ser una alternativa de menor costo y complejidad, pero depende de la capacidad del switch y puede perder paquetes ante congestión. TAP puede ofrecer una copia más fiel del tráfico, con el costo y la instalación física que eso implica.

---

# 6. Alternativas de Captura

## SPAN

Mecanismo de duplicación de tráfico configurado en un switch físico.

---

### Caso de Uso

Laboratorios y redes físicas de clientes cuando se tenga autorización y capacidad en el switch. No aplica como mecanismo de captura dentro de la red cloud.

---

## TAP

Dispositivo físico que entrega una copia del tráfico de un enlace de red al sensor.

---

### Caso de Uso

Entornos físicos donde se requiera alta fidelidad y exista una necesidad operativa o normativa documentada.

---

## Cloud Traffic Mirroring

Para producción Cloud First se requiere definir cómo se entregará al sensor una copia del tráfico de las fuentes acordadas. La capacidad del proveedor cloud seleccionado será evaluada antes de habilitar VIGILES en producción. La selección de proveedor y el mecanismo concreto siguen pendientes; las opciones siguientes no están aprobadas ni se consideran desplegadas.

### AWS

AWS Traffic Mirroring.

---

### GCP

Google Cloud Packet Mirroring.

---

### Validación requerida

Antes de aceptar la captura de producción, se deben acordar y probar las fuentes de tráfico dentro del alcance, la cobertura efectiva, la pérdida de paquetes, las limitaciones del mecanismo, el costo y los requisitos de privacidad y residencia de datos. No se debe asumir visibilidad total de todos los activos o flujos.

---

# 7. Arquitectura del Sensor

## Sistema Operativo

Ubuntu Server LTS.

---

## Componentes Previstos del Sensor

```text

Suricata

Zeek

Wazuh Agent (ruta recomendada para recolección local, sujeta a prueba)

```

El sensor sigue perteneciendo a VIGILES; el Wazuh Agent se utiliza únicamente para recolectar y transportar sus logs hacia Wazuh Manager. La prueba de integración debe validar formatos, decodificación, volumen, pérdida de eventos y retención en OpenSearch.

Filebeat y Metricbeat no se consideran componentes instalados del MVP. Su estado, beneficios y etapa de evaluación se documentan en la sección de herramientas futuras del Technology Stack.

---

## Requisitos Iniciales

| Recurso | Valor |

|----------|----------|

| CPU | 4 vCPU |

| RAM | 8 GB |

| Disco | 100 GB SSD |

---

## Requisitos Recomendados

| Recurso | Valor |

|----------|----------|

| CPU | 8 vCPU |

| RAM | 16 GB |

| Disco | 500 GB SSD |

---

# 8. Suricata

## Objetivo

Detectar actividad maliciosa conocida.

---

## Fuentes Analizadas

- DNS

- HTTP

- HTTPS

- SMB

- SSH

- TLS

- ICMP

---

## Formato de Salida

```text

eve.json

```

---

## Categorías Iniciales

### Reconnaissance

- Nmap

- Discovery

---

### Credential Access

- Brute Force

- Password Spraying

---

### Command and Control

- DNS Tunneling

- Known C2

---

### Malware

- IOC Matching

---

## Gestión de Reglas

Fuentes previstas:

- Emerging Threats Open

- Reglas propias

---

# 9. Zeek

## Objetivo

Generar contexto y metadatos.

---

## Filosofía

Zeek no genera alertas principalmente.

Genera contexto.

---

## Logs Principales

### conn.log

Conexiones.

---

### dns.log

Resoluciones DNS.

---

### http.log

Tráfico HTTP.

---

### ssl.log

Sesiones TLS.

---

### files.log

Transferencia de archivos.

---

### notice.log

Eventos relevantes.

---

# 10. Modelo de Datos

## Suricata

Campos mínimos:

```text

timestamp

src_ip

dest_ip

event_type

alert.signature

```

---

## Zeek

Campos mínimos:

```text

ts

id.orig_h

id.resp_h

proto

service

```

---

# 11. Flujo de Datos

```mermaid

flowchart TB
    Traffic["Network Traffic"] --> Suricata
    Traffic --> Zeek
    Suricata --> SensorAgent["Wazuh Agent<br/>en sensor VIGILES"]
    Zeek --> SensorAgent
    SensorAgent --> Manager["Wazuh Manager<br/>PRAETORIUM"]
    Manager --> OpenSearch
    OpenSearch --> Detection["CENTURIO: Detection"]
    OpenSearch --> Hunting["Threat Hunting"]
    OpenSearch --> IR["TRIBUNUS: Incident Response"]

```

---

# 12. Casos de Uso Iniciales

## Identificación de Escaneos

Ejemplos:

- Nmap

- Masscan

---

## Detección de Fuerza Bruta

Ejemplos:

- SSH

- RDP

- SMB

---

## Detección de C2

Ejemplos:

- Beaconing

- DNS anómalo

---

## DNS Sospechoso

Ejemplos:

- DGA

- Dominios recientemente registrados

---

## Movimiento Lateral

Ejemplos:

- SMB

- PsExec

- WinRM

---

# 13. Integración con PRAETORIUM

La telemetría deberá indexarse en:

```text

suricata-*

zeek-*

```

---

## Visualización

Dashboards separados.

---

## Correlación

Posibilidad de relacionar:

- Host

- IP

- Usuario

- Proceso

---

# 14. Integración con CENTURIO
VIGILES alimenta:

- Sigma

- Suricata Rules

- Zeek Scripts

---

## Objetivo

Construir detecciones basadas en:

- Firma

- Comportamiento

- Contexto

---

# 15. Integración con TRIBUNUS
VIGILES proporciona:

- Evidencia técnica

- Historial de comunicaciones

- IOC

- Contexto temporal

---

# 16. Integración con CONSILIUM

Los agentes futuros utilizarán esta capa para:

## OPTIO (Triage Agent)

Evaluar alertas de red.

---

## EXPLORATOR (Threat Hunter Agent)

Generar consultas.

---

## SCRIBA (Reporting Agent)

Crear narrativas de ataque.

---

## ARCHITECTUS (Detection Engineer Agent)

Generar reglas Suricata.

---

# 17. Estrategia de Retención

La retención de telemetría de red es de **365 días totales desde la ingesta**. Los periodos son tramos de un mismo ciclo, no duraciones que se suman:

| Tiempo desde la ingesta | Nivel de almacenamiento | Duración |
|---|---|---:|
| Días 1–90 | Hot / online | 90 días |
| Días 91–180 | Warm | 90 días |
| Días 181–365 | Archive | 185 días |

Al concluir el día 365, los datos se eliminan salvo que un contrato, requisito aplicable o retención legal documentada requiera conservarlos por más tiempo. Consultar [Privacidad y Protección de Datos](../architecture/06-privacy-and-data-protection.md).

Este ciclo es una línea base de diseño y dimensionamiento, no un mínimo legal universal. La retención aprobada para cada tenant debe considerar la LFPDPPP y, cuando corresponda, GDPR u otras leyes aplicables, además de la finalidad y el contrato.

---

# 18. Hardening

## Sensor

- Sin acceso directo desde Internet.

- Administración restringida.

- Actualizaciones periódicas.

---

## Suricata

- Reglas firmadas.

- Actualización controlada.

---

## Zeek

- Scripts versionados.

- Cambios auditados.

---

## OpenSearch

- TLS obligatorio.

- Control de acceso.

---

# 19. Riesgos

## Captura Insuficiente

Consecuencia:

- Pérdida de visibilidad.

---

## Saturación de Tráfico

Consecuencia:

- Pérdida de paquetes.

---

## Falsos Positivos

Consecuencia:

- Fatiga operativa.

---

## Retención Deficiente

Consecuencia:

- Investigación limitada.

---

# 20. KPIs

## Cobertura de Red

Porcentaje de activos visibles.

---

## Eventos por Segundo

EPS de red.

---

## DNS Observado

Dominios monitorizados.

---

## Detecciones Generadas

Alertas válidas por periodo.

---

## Ratio Falso Positivo

Medición continua.

---

# 21. Criterios de Aceptación

La capa Network Detection se considerará completada cuando:

- [ ] Suricata operativo.

- [ ] Zeek operativo.

- [ ] Captura validada para las fuentes de tráfico acordadas en el entorno cloud seleccionado; cobertura, limitaciones, pérdida de paquetes, costo y requisitos de privacidad documentados.

- [ ] Logs de Suricata y Zeek recolectados por el Wazuh Agent del sensor, procesados por Wazuh Manager e indexados según la retención definida, con pérdida y volumen validados.

- [ ] Eventos indexados.

- [ ] Dashboards operativos.

- [ ] Casos de uso iniciales implementados.

- [ ] Retención definida.

- [ ] Hardening aplicado.

- [ ] Integración con PRAETORIUM validada.

- [ ] Integración con IR validada.