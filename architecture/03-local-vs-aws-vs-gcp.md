# CASTRUM: Estrategia Cloud AWS vs GCP

> Comparativa estratégica para seleccionar el proveedor cloud de SPQR-INTELL.

---

# Estado Actual

Decisión vigente:

✅ Cloud First

AWS y GCP son las opciones candidatas. La selección final del proveedor queda pendiente de evaluación técnica, operativa, económica y regulatoria.

# Objetivo

Comparar AWS y GCP para desplegar la plataforma directamente en la nube, sin una fase inicial de operación on-premise.

La arquitectura debe conservar portabilidad entre proveedores y evitar que servicios propietarios sean dependencias críticas.

---

# Alternativa Descartada como Estrategia Inicial: Infraestructura Local

## Ventajas

- Puede reducir costos de laboratorio.
- Permite aprendizaje práctico.
- Ofrece control directo de la infraestructura.

## Desventajas

- Escalado limitado.
- Gestión propia de infraestructura.

La infraestructura local deja de ser la plataforma inicial o el destino de producción. Podrá utilizarse para desarrollo, pruebas o laboratorios cuando resulte útil.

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