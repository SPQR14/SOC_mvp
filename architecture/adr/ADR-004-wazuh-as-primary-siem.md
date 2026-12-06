# ADR-004: PRAETORIUM Wazuh as Primary SIEM

## Estado

Accepted

## Contexto

SPQR-INTELL requiere una plataforma SIEM que reciba telemetría de endpoints, genere alertas y permita integrar almacenamiento y búsqueda. La selección debe ser compatible con el despliegue cloud en AWS o GCP y evitar dependencia central de un servicio SIEM propietario.

## Decisión

Adoptar Wazuh como componente SIEM principal de PRAETORIUM, integrado con OpenSearch. Wazuh también será una fuente central de alertas y telemetría de endpoint.

## Consecuencias

- Wazuh proporcionará colección, reglas, alertas, FIM, detección de vulnerabilidades y monitoreo de cumplimiento.
- La implementación y el dimensionamiento se validarán en el entorno cloud seleccionado.
- Se requiere tuning continuo y gestión de la curva de aprendizaje.
- OpenSearch se mantiene como plataforma de indexación y búsqueda según ADR-005.

## Alternativas Consideradas

- Elastic Security
- Graylog
- Security Onion
- Splunk Enterprise Security

La evaluación de Elastic Security podrá retomarse si surgen necesidades concretas que Wazuh no cubra.
