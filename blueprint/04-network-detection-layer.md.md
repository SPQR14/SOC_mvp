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

## Vendor Agnostic

La plataforma debe desplegarse en AWS o GCP sin depender de herramientas propietarias. Los sensores se ubicarán donde puedan observar el tráfico de red de los activos monitorizados; un laboratorio local podrá utilizarse para pruebas, pero no será el entorno inicial de producción.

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

NET[Network Traffic]

--> S[Suricata]

NET

--> Z[Zeek]

S

--> O[OpenSearch]

Z

--> O

O

--> W[Wazuh Dashboards]

O

--> T[Threat Hunting]

O

--> H[TheHive]

```

---

# 5. Topologías de Captura

## Topología de Laboratorio (Desarrollo y Pruebas)

Esta topología sirve para validar la captura en laboratorio. No representa el entorno inicial de producción, que será cloud-first; los sensores de producción deberán desplegarse donde tengan visibilidad sobre el tráfico de los activos monitorizados.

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

## Topología Recomendable

Uso de SPAN Port.

---

### Ventajas

- Simplicidad.

- Bajo coste.

- Fácil implementación.

---

### Desventajas

- Posibles pérdidas.

- Dependencia del switch.

---

# 6. Alternativas de Captura

## SPAN

Port Mirroring.

---

### Caso de Uso

Laboratorios.

PYMEs.

Primeros clientes MSSP.

---

## TAP

Network TAP.

---

### Caso de Uso

Entornos críticos.

Cumplimiento normativo.

Alta fidelidad.

---

## Cloud Traffic Mirroring

Para futuras implementaciones.

### AWS

Traffic Mirroring.

---

### GCP

Packet Mirroring.

---

# 7. Arquitectura del Sensor

## Sistema Operativo

Ubuntu Server LTS.

---

## Componentes Instalados

```text

Suricata

Zeek

Filebeat

Metricbeat

```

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

Traffic

--> Suricata

Traffic

--> Zeek

Suricata

--> OpenSearch

Zeek

--> OpenSearch

OpenSearch

--> Detection

OpenSearch

--> Hunting

OpenSearch

--> IR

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

## Online

```text

90 días

```

---

## Warm

```text

180 días

```

---

## Archivo

```text

1 año

```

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

- [ ] Captura de tráfico funcional.

- [ ] Eventos indexados.

- [ ] Dashboards operativos.

- [ ] Casos de uso iniciales implementados.

- [ ] Retención definida.

- [ ] Hardening aplicado.

- [ ] Integración con PRAETORIUM validada.

- [ ] Integración con IR validada.