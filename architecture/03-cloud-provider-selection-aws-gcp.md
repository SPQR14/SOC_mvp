# CASTRUM: Estrategia Cloud AWS vs GCP

> Comparativa estratégica para seleccionar el proveedor cloud de SPQR-INTELL.

---

# Estado Actual

Decisión vigente:

✅ Cloud First

AWS y GCP son las opciones candidatas. La selección final del proveedor queda pendiente de evaluación técnica, operativa, económica y regulatoria.

# Objetivo

Comparar AWS y GCP para desplegar directamente en la nube la primera plataforma operada por SPQR-INTELL, sin una fase inicial de operación on-premise.

La arquitectura busca conservar portabilidad entre proveedores y evitar que servicios propietarios sean dependencias críticas cuando exista una alternativa viable. Esta es una meta de diseño, no una garantía de migración automática ni un compromiso de tiempo de migración.

Por separado, se está evaluando ofrecer una modalidad on-premise a clientes que tengan restringido el uso de la nube. Esta posibilidad no cambia el alcance Cloud First de la primera plataforma operada por SPQR-INTELL; no hay una arquitectura, tecnología, política de soporte ni decisión aprobada para la oferta on-premise. También se deberá evaluar qué integraciones externas son aceptables en esa modalidad, en particular el egreso de datos hacia la API de modelo de CONSILIUM y la posibilidad de deshabilitar esa capacidad por tenant.

## Portabilidad y Migración

Terraform y los contenedores ayudan a reproducir infraestructura y aplicaciones, pero no hacen portables por sí solos el estado, los datos, las identidades, las redes, los secretos ni las integraciones específicas de cada proveedor.

No existe una promesa de migración entre AWS y GCP en menos de 48 horas. Cualquier objetivo de tiempo deberá definirse después de precisar el alcance de la migración —servicios, datos, interrupción tolerable y RPO— y validarse mediante un ejercicio representativo de provisión, transferencia, corte y recuperación. Hasta entonces, el tiempo de migración permanece por determinar.

---

# Estrategia Inicial Descartada: Plataforma Local First

## Ventajas

- Puede reducir costos de laboratorio.
- Permite aprendizaje práctico.
- Ofrece control directo de la infraestructura.

## Desventajas

- Escalado limitado.
- Gestión propia de infraestructura.

Se descartó iniciar la plataforma operada por SPQR-INTELL en infraestructura local y migrarla después a la nube. Esa decisión no descarta una futura oferta on-premise desplegada en la infraestructura de un cliente con restricciones de nube; dicha modalidad sigue en evaluación y requerirá una decisión arquitectónica independiente. Los entornos locales también podrán utilizarse para desarrollo, pruebas o laboratorios cuando resulte útil.

---

# Opción 1: AWS

## Servicios Relevantes

- IAM
- Organizations
- GuardDuty
- Security Hub
- Security Lake
- Bedrock
- CloudTrail
- Inspector

## Ventajas

- Ecosistema de seguridad muy maduro.
- Excelente preparación para certificaciones.

## Desventajas

- Costes continuos.
- Curva de aprendizaje amplia.

---

# Opción 2: GCP

## Servicios Relevantes

- Security Command Center
- Cloud Audit Logs
- Vertex AI

## Ventajas

- IA muy avanzada.
- Integraciones modernas.

## Desventajas

- Menor adopción en entornos SOC.

---

# Estrategia de Implementación

La estrategia aprobada es:

```text
Cloud First: AWS o GCP
↓
Evaluación técnica, económica y regulatoria
↓
Selección del proveedor cloud
↓
Diseño de la arquitectura objetivo
↓
Despliegue cloud y validación operativa
```

---

# Criterios para Seleccionar el Proveedor

La comparación deberá considerar:

- Costos de cómputo, almacenamiento, red y transferencia de datos.
- Disponibilidad de servicios y regiones requeridos.
- Residencia y protección de datos.
- Capacidades de seguridad, IAM, auditoría y cumplimiento.
- Necesidades de escalado y servicios gestionados.
- Experiencia operativa del equipo en AWS y GCP.
- Facilidad de automatización y portabilidad mediante contenedores e infraestructura como código.

La recomendación de un proveedor en la comparativa técnica no constituye por sí misma una decisión de selección.