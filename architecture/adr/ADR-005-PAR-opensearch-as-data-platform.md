# ADR-005: PRAETORIUM OpenSearch Data Platform

## Estado

Partially superseded by ADR-019. OpenSearch remains the approved data and search platform; only the selection of OpenSearch Dashboards as the MVP interface is superseded.

## Contexto

PRAETORIUM necesita almacenar, indexar y buscar eventos y alertas generados por Wazuh y los sensores de red. La plataforma debe poder ejecutarse en AWS o GCP y soportar hunting e integración con dashboards.

## Decisión

Utilizar OpenSearch como plataforma de datos y búsqueda del SIEM inicial, junto con OpenSearch Dashboards. Wazuh mantendrá su función como SIEM principal de acuerdo con ADR-004.

## Consecuencias

- OpenSearch será dependiente crítico para SIEM, hunting, IR, SOAR y consultas de IA.
- El dimensionamiento de memoria, almacenamiento y retención debe validarse con cargas reales en cloud.
- Se deben contemplar consumo elevado de RAM, crecimiento de almacenamiento y complejidad de escalado.
- ClickHouse permanece como evolución analítica futura de PRAETORIUM y no forma parte del MVP inicial.

## Alternativas Consideradas

- Elasticsearch
- Graylog
- ClickHouse
