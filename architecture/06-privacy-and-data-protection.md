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
- Evidencia y artefactos de casos de clientes

---

## Datos Personales

Información que identifica a una persona.

Ejemplos:

- Nombre de usuario
- Correo electrónico
- Dirección IP asociada
- Logs de autenticación
- Evidencia que contiene identificadores personales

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

# Aplicabilidad normativa

SPQR-INTELL toma la LFPDPPP como marco de referencia para su operación en México; la aplicabilidad y las obligaciones concretas deben validarse para cada tratamiento y relación con el cliente. Cuando el tenant, los titulares, el procesamiento o la prestación del servicio involucren otras jurisdicciones, se deben evaluar también GDPR u otras leyes de privacidad y protección de datos que resulten aplicables.

Esta documentación define controles de arquitectura y no sustituye asesoría jurídica. Antes de habilitar un tenant, se deben registrar su jurisdicción, finalidades del tratamiento, categorías de datos, roles de las partes, obligaciones contractuales y requisitos de conservación o eliminación aplicables.

# Retención

La retención se controla por tipo de dato y tenant. Los niveles hot, warm y archive son etapas del almacenamiento; no extienden por sí mismos el periodo total. Los plazos de la tabla son líneas base operativas del proyecto, no mínimos legales universales. Deben ajustarse cuando la finalidad, la LFPDPPP, GDPR u otra norma aplicable, un contrato o una retención legal exijan un plazo distinto. Se conservarán los datos solo durante el periodo justificado y, al vencer, se eliminarán o anonimizarán de forma controlada, salvo una excepción documentada.

| Tipo de dato | Periodo y ciclo | Inicio y excepción |
|---|---|---|
| Telemetría de seguridad de clientes | Línea base de 365 días totales: días 1–90 hot/online, 91–180 warm y 181–365 archive. | Desde la ingesta. Ajustar por tenant según finalidad, jurisdicción, contrato y requisitos aplicables; eliminar o anonimizar al vencer el plazo aprobado, salvo excepción documentada. |
| Casos y evidencia asociada | Línea base de al menos un año después del cierre del caso. | Desde el cierre; no purgar automáticamente casos activos. Las solicitudes de eliminación o restricción y las retenciones legales deben evaluarse y documentarse por tenant conforme a la finalidad, el contrato y los requisitos aplicables. |
| Logs operativos internos | Línea base de 90 días, conforme a la estrategia de logging de la plataforma. | Se distinguen de la telemetría de seguridad de clientes; cualquier extensión o reducción debe justificarse y documentarse. |
| Documentación general interna | Mientras siga vigente y no contenga datos de clientes. | No implica retención indefinida de datos personales. Reportes, evidencias y documentación vinculados a un cliente siguen la política de ese tenant. |

La política aprobada para cada tenant debe definir el plazo, su fecha de inicio, los niveles de almacenamiento, las excepciones, la eliminación o anonimización y la evidencia de cumplimiento antes de habilitar la eliminación automática.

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