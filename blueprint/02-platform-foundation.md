# CASTRUM: Fundamentos de Plataforma

> Este documento define los requisitos de cómputo, redes, almacenamiento y operación de la primera implementación operativa cloud de CASTRUM. La posible oferta on-premise para clientes con restricciones de uso de la nube se evalúa como una modalidad futura y no forma parte del despliegue inicial aprobado.

> Constituye la base sobre la que se desplegarán todas las capacidades futuras del sistema.

---

# 1. Objetivo

## Propósito

Establecer una plataforma cloud reproducible, segura y escalable que permita ejecutar los componentes del SOC utilizando contenedores en AWS o GCP.

La plataforma debe:

- Permitir despliegues consistentes.

- Facilitar la recuperación ante desastres.

- Minimizar dependencias de servicios gestionados propietarios cuando exista una alternativa viable.

- Desplegarse directamente en la nube y conservar portabilidad entre proveedores.

- Servir como base para un futuro MSSP multi-tenant.

---

# 2. Perfiles de Cómputo Cloud

Los siguientes perfiles son capacidades agregadas de referencia para el entorno CASTRUM en AWS o GCP, no tamaños de instancias específicos ni recursos por nodo. Deben validarse con pruebas de carga, costos y disponibilidad en el proveedor seleccionado.

La capacidad de disco de cada perfil no dimensiona por sí sola el almacenamiento persistente de telemetría ni sus respaldos. Estos volúmenes se calculan aparte según ingesta, retención, réplicas, expansión física de índices, crecimiento y recuperación. La conciliación con el escenario piloto se documenta en la [evaluación cloud](../docs/evaluations/cloud-provider-comparison-and-lfpdppp.md).

## Perfil Mínimo

Orientado a pruebas de concepto ejecutadas en la nube.

| Recurso | Recomendación |

|----------|----------|

| CPU | 8 vCPU |

| RAM | 32 GB |

| Disco | 1 TB SSD |

| Red | 1 Gbps |

| Sistema Operativo | Ubuntu Server LTS |

---

## Perfil Recomendado

Orientado a operación continua.

| Recurso | Recomendación |

|----------|----------|

| CPU | 16 vCPU |

| RAM | 64 GB |

| Disco | 2 TB NVMe |

| Red | 1 Gbps |

| Backup | Cloud First: almacenamiento cloud independiente del volumen primario. On-premise para clientes: destino local dedicado, como NAS, únicamente como opción en evaluación. |

---

## Perfil MSSP Inicial

Hasta 10 clientes pequeños.

| Recurso | Recomendación |

|----------|----------|

| CPU | 32 vCPU |

| RAM | 128 GB |

| Disco | 4 TB NVMe |

| Red | 10 Gbps recomendable |

| Backup | Cloud First: almacenamiento cloud dedicado. On-premise para clientes: NAS o almacenamiento administrado en sitio del cliente, sujeto a evaluación. |

---

La opción on-premise del perfil MSSP se refiere a una posible plataforma desplegada en la infraestructura del cliente cuando este no pueda usar la nube. No cambia la decisión Cloud First para la primera implementación operativa de SPQR-INTELL y no aprueba un producto NAS, una arquitectura local ni un procedimiento de respaldo. Estos deben definirse para esa modalidad antes de ofrecerla.

# 3. Sistema Operativo Base

## Plataforma Seleccionada

Ubuntu Server LTS.

Motivos:

- Ecosistema amplio.

- Compatibilidad con Docker.

- Soporte empresarial.

- Comunidad madura.

---

## Fuera de Alcance Inicial

- Windows Server

- Kubernetes

- OpenShift

- VMware Tanzu

---

# 4. Principios de Foundation

## Simplicidad

La complejidad solo se introduce cuando existe una necesidad demostrable.

---

## Reproducibilidad

Todo despliegue debe poder recrearse desde cero.

---

## Seguridad por Defecto

Las configuraciones inseguras deberán evitarse desde el diseño.

---

## Infraestructura Documentada

Todo componente debe estar documentado.

---

# 5. Arquitectura de Despliegue Cloud

## Topología Inicial

```mermaid
flowchart LR
    Internet --> CloudNetwork["VPC / VPC equivalente en AWS o GCP"]
    CloudNetwork --> ReverseProxy["Traefik"]
    ReverseProxy --> SOCRuntime["Cómputo cloud del SOC"]
    SOCRuntime --> Wazuh
    SOCRuntime --> OpenSearch
    SOCRuntime --> Suricata
    SOCRuntime --> Zeek
    SOCRuntime --> TheHive
    SOCRuntime --> Shuffle
    SOCRuntime --> AI
```

---

## Entorno de Cómputo Principal

Responsabilidades:

- Ejecución de contenedores.
- Almacenamiento principal.
- Gestión de redes Docker.
- Copias de seguridad.

La implementación concreta podrá utilizar una o varias instancias de cómputo cloud, según la arquitectura que se defina para AWS o GCP.

---

# 6. Arquitectura de Red

## Segmentación Lógica

La plataforma debe segmentarse en dominios claramente definidos.

La segmentación se implementará dentro de la red virtual del proveedor seleccionado, mediante subredes y controles de tráfico equivalentes. Los nombres de redes de esta sección son dominios lógicos y no seleccionan servicios específicos de AWS o GCP.

---

### Management Network

Administración.

Ejemplos:

- SSH

- Gestión de contenedores

---

### Monitoring Network

Telemetría.

Ejemplos:

- Wazuh

- Suricata

- Zeek

---

### Application Network

Aplicaciones.

Ejemplos:

- TheHive

- Shuffle

- Cortex

---

### Data Network

Almacenamiento.

Ejemplos:

- OpenSearch

---

Los dominios **Management**, **Monitoring**, **Application** y **Data** describen funciones de segmentación en la red virtual cloud; no son nombres de redes Docker. La correspondencia conceptual con las redes de ejecución `soc-*`, incluidos los flujos de telemetría y la ruta de ingreso de agentes y sensores, se documenta en [Redes y conectividad de CASTRUM](../infrastructure/02-networking.md). La modalidad on-premise para clientes requerirá validar esta segmentación en el entorno soportado y sigue en evaluación.

# 7. Redes Docker

## Red Externa

```text

soc-external

```

Acceso de usuarios.

---

## Red de Gestión

```text

soc-management

```

Administración interna.

---

## Red de Aplicaciones

```text

soc-apps

```

Comunicación entre plataformas.

---

## Red de Datos

```text

soc-data

```

Índices y almacenamiento.

---

# 8. Stack Tecnológico Base

## PRAETORIUM (SIEM)

- Wazuh

- OpenSearch

---

## VIGILES (NDR)

- Suricata

- Zeek

---

## TRIBUNUS (IR)

- TheHive

- Cortex

---

## LEGATUS (SOAR)

- Shuffle

---

## CONSILIUM (IA)

- API de modelo fundacional (proveedor y modelo pendientes)

- LangGraph

- Skills por agente

- RAG obligatorio; implementación pendiente de ADR-012 y ADR-013

---

## CASTRUM: Proxy

- Traefik

---

# 9. Reverse Proxy

## Herramienta Seleccionada

Traefik.

---

## Razones

### Integración Docker

Descubrimiento automático.

### Gestión TLS

Automática.

### Simplicidad Operativa

Menor carga administrativa.

---

## Servicios Expuestos

- Wazuh Dashboard

- TheHive

- Shuffle

---

# 10. Estrategia TLS

## Objetivo

Todo servicio accesible mediante HTTPS.

---

## Autoridad Certificadora

Evaluar:

- Smallstep

- step-ca

---

## Requisitos

- Certificados internos.

- Rotación periódica.

- Validación automática.

---

# 11. Gestión de Secretos

## Principio

Ningún secreto debe almacenarse en Git.

---

## Se consideran secretos

- Contraseñas

- API Keys

- Tokens

- Certificados privados

---

## Estrategia Inicial

Docker Secrets.

---

## Estrategia Futura

HashiCorp Vault.

---

# 12. Estructura Propuesta del Repositorio de Implementación

> Esta es una propuesta para un repositorio de implementación futura; no describe la estructura actual de este repositorio documental. Las carpetas se crearán cuando existan artefactos reales.

```text

soc-platform/

├── blueprint/

├── diagrams/

├── infrastructure/

├── configs/

├── wazuh/

├── opensearch/

├── suricata/

├── zeek/

├── thehive/

├── cortex/

├── shuffle/

├── ai/

├── detections/

├── hunting/

├── runbooks/

├── scripts/

├── backups/

├── reports/

├── clients/

└── cloud/

```

---

# 13. Niveles de Criticidad para Recuperación

Estos niveles expresan criticidad y prioridad de recuperación; no son los niveles de almacenamiento hot, warm y archive ni definen por sí solos la retención. La política de retención se especifica en [Privacidad y Protección de Datos](../architecture/06-privacy-and-data-protection.md), [PRAETORIUM](03-siem-layer.md) y [VIGILES](04-network-detection-layer.md).

## Nivel 1: Crítico

Datos críticos.

Ejemplos:

- OpenSearch

- Wazuh

- TheHive

- Evidencia y artefactos asociados a casos de clientes

---

## Nivel 2: Configuración

Configuración.

Ejemplos:

- Docker Compose

- Config Files

- Playbooks

---

## Nivel 3: Documentación General

Documentación.

Ejemplos:

- Documentación interna de la plataforma

- Informes internos

- Reportes sanitizados sin evidencia ni datos de clientes

---

# 14. Estrategia de Backups

## Backup Diario

Configuración.

Incluye:

- Compose

- Configs

- Scripts

---

## Backup Semanal

Respaldo completo de referencia para los datos críticos.

Incluye:

- Índices OpenSearch

- Casos TheHive

---

## Puntos de Recuperación Diarios

Mantener un punto de recuperación recuperable de los datos críticos al menos cada 24 horas, además del respaldo completo semanal.

- Usar copias incrementales solo cuando el mecanismo disponible las soporte y se valide su restauración.
- Si no se soportan incrementales, realizar copias completas con frecuencia diaria.
- Proteger las copias fuera del almacenamiento primario.

---

## Backup Mensual

Prueba de restauración de los respaldos. Medir los resultados y compararlos con las referencias actuales de RPO de 24 horas y RTO de 4 horas; los valores no son SLA ni objetivos finales aprobados por servicio.

---

## Referencias de recuperación

Los valores siguientes son referencias de diseño para CASTRUM, no compromisos de servicio. El alcance por componente y tenant, así como su aprobación final, siguen pendientes.

### RPO

```text

Máximo 24 horas

```

---

### RTO

```text

4 horas

```

---

# 15. Hardening Baseline

## Sistema Operativo

### SSH

- Deshabilitar root.

- Deshabilitar password authentication.

- Utilizar llaves.

---

### Firewall

Opciones:

- UFW

- nftables

---

### Actualizaciones

Actualizaciones periódicas.

---

## Docker

### Imágenes

Solo imágenes oficiales.

---

### Contenedores

Ejecutar con mínimos privilegios.

---

### Redes

Separadas por función.

---

## Auditoría

### Herramientas

- auditd

- journald

---

# 16. Logging Interno

## Objetivo

Disponer de trazabilidad completa.

---

## Componentes

- Docker Logs

- System Logs

- Audit Logs

---

## Retención Recomendada

```text

90 días

```

Este periodo aplica a logs operativos internos de Docker, sistema y auditoría. La telemetría de seguridad de clientes sigue el ciclo total de 365 días definido en los documentos de PRAETORIUM y VIGILES.

---

# 17. Procedimiento de Actualización

## Fase 1

Snapshot.

---

## Fase 2

Backup.

---

## Fase 3

Actualización en staging.

---

## Fase 4

Validación funcional.

---

## Fase 5

Producción.

---

## Fase 6

Monitorización posterior.

---

# 18. Recuperación ante Desastres

## Escenario 1

Fallo de contenedor.

Acción:

- Restaurar contenedor.

- Validar integraciones.

---

## Escenario 2

Pérdida de índices.

Acción:

- Restaurar snapshot OpenSearch.

---

## Escenario 3

Pérdida total del host.

Acción:

- Provisionar nuevo host.

- Restaurar backups.

- Recrear plataforma.

---

# 19. Métricas Operativas

## Disponibilidad

Objetivo:

```text

99 %

```

---

## Consumo

Monitorizar:

- CPU

- RAM

- Disco

---

## Crecimiento

Monitorizar:

- Eventos por día

- Alertas por día

- Casos por mes

---

# 20. Criterios de Aceptación

CASTRUM se considerará implementado cuando:

- [ ] Docker Compose despliega todos los componentes.

- [ ] Redes segmentadas.

- [ ] TLS operativo.

- [ ] Backup documentado.

- [ ] Restore documentado.

- [ ] Procedimiento de actualización definido.

- [ ] Hardening aplicado.

- [ ] Repositorio estructurado.

- [ ] Observabilidad funcional.

- [ ] Documentación actualizada.

---