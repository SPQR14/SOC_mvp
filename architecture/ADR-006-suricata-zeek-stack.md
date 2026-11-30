# ADR-006: VIGILES Suricata and Zeek

## Estado

Accepted

## Contexto

VIGILES debe complementar la telemetría de endpoints con visibilidad de red, alertas basadas en firmas, metadatos de protocolos y contexto para threat hunting. La arquitectura debe desplegarse en AWS o GCP y conservar independencia de herramientas propietarias.

## Decisión

Utilizar Suricata y Zeek como sensores complementarios:

- Suricata para IDS, detección basada en firmas, alertas e IOC matching.
- Zeek para metadatos, análisis de protocolos, hunting y contexto de investigación.

## Consecuencias

- Los eventos de ambos sensores se integrarán con PRAETORIUM.
- La captura debe diseñarse considerando dónde se encuentra el tráfico monitorizado y qué mecanismos de mirroring están disponibles.
- La captura completa de paquetes no será el valor predeterminado; se priorizarán metadatos cuando sea adecuado.
- El uso de SPAN, TAP o mecanismos cloud de mirroring se decidirá según el entorno y los requisitos de visibilidad.

## Alternativas Consideradas

- Suricata: Snort y Security Onion NIDS.
- Zeek: Arkime y NetworkMiner.
