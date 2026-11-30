# IMPERIUM: Privacidad y Protección de Datos

> Este documento define los criterios de privacidad, protección de datos y cumplimiento normativo de la plataforma SOC.

---

# Objetivo

Garantizar que la arquitectura del SOC integre la protección de datos desde el diseño.

Principios:

- Privacy by Design
- Security by Design
- Least Privilege
- Need to Know

---

# Alcance

Aplica a:

- Wazuh
- OpenSearch
- TheHive
- Cortex
- Shuffle
- IA
- RAG
- Runbooks
- Documentación

---

# Clasificación de Datos

## Datos Públicos

Información que puede divulgarse sin restricciones.

Ejemplos:

- Documentación pública
- MITRE ATT&CK
- IOC públicos

---

## Datos Internos

Información de uso interno del laboratorio.

Ejemplos:

- Diagramas
- Configuraciones
- Procedimientos

---

## Datos Sensibles

Información cuyo acceso debe limitarse.

Ejemplos:

- Credenciales
- API Keys
- Certificados
- Configuración de producción

---

## Datos Personales

Información que identifica a una persona.

Ejemplos:

- Nombre de usuario
- Correo electrónico
- Dirección IP asociada
- Logs de autenticación

---

# Componentes con Riesgo de Datos Personales

## Wazuh

Puede almacenar:

- Usuarios
- IPs
- Hostnames
- Eventos

---

## OpenSearch

Puede contener:

- Índices históricos
- Evidencias
- Alertas

---

## TheHive

Puede almacenar:

- Casos
- Evidencias
- Reportes

---

## CONSILIUM

Puede procesar:

- Alertas
- Casos
- Telemetría

---

# Requisitos para IA

## Prohibido

- Mezclar tenants
- Exponer datos sensibles
- Utilizar información privada fuera del contexto autorizado

---

## Obligatorio

- Trazabilidad
- Justificación de respuestas
- Contexto limitado

---

# Retención

## Logs SOC

90 días online.

---

## Casos

1 año mínimo.

---

## Documentación

Retención indefinida.

---

# Auditoría

Debe registrarse:

- Acceso a datos
- Consultas críticas
- Exportaciones
- Actividad administrativa

---

# Futuro MSSP

Todo diseño debe contemplar:

- Separación de clientes
- Segregación lógica
- Control de acceso por tenant