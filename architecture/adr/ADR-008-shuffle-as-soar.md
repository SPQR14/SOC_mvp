# ADR-008: LEGATUS Shuffle as SOAR

## Estado

Accepted

## Contexto

LEGATUS requiere orquestar integraciones y automatizar tareas repetitivas de enriquecimiento, investigación, creación de casos, notificación y reporting.

## Decisión

Adoptar Shuffle como plataforma SOAR inicial.

## Consecuencias

- Shuffle integrará Wazuh, OpenSearch, TheHive, Cortex y fuentes externas según los casos de uso aprobados.
- Los workflows deberán registrar inicio, resultado, errores, usuario, evidencias y tenant cuando aplique.
- Las acciones críticas —por ejemplo, contención, aislamiento o cambios en producción— requerirán aprobación humana.
- Las automatizaciones deben contemplar errores de autenticación, timeouts, APIs no disponibles y datos incompletos.

## Alternativas Consideradas

- StackStorm
- n8n
- Cortex XSOAR

La selección se basa en su disponibilidad Open Source, despliegue accesible e integración con operaciones SOC.
