# ADR-001: CASTRUM Local-First Strategy (superseded by ADR-016)

## Estado

Superseded by ADR-016.

## Contexto

La estrategia inicial buscaba construir primero un SOC local basado en contenedores, con control directo de la infraestructura, costos iniciales reducidos y sin dependencia de un proveedor cloud.

## Decisión Histórica

La primera propuesta fue desplegar el SOC en infraestructura local y evaluar después una migración parcial o híbrida a AWS o GCP.

Esta decisión ya no define la estrategia vigente. ADR-016 la reemplaza y establece Cloud First.

## Consecuencias Históricas

- Se priorizaron Docker y Docker Compose.
- Se planteó Ubuntu Server LTS como sistema operativo base.
- Se pospuso la selección de servicios cloud.
- La infraestructura local se conserva como alternativa para laboratorio, desarrollo y pruebas, no como plataforma operativa inicial.

## Referencias

- [ADR-016: Cloud First Strategy](ADR-016-cloud-first-strategy.md)
- [Estrategia Cloud: AWS vs GCP](../03-cloud-provider-selection-aws-gcp.md)
