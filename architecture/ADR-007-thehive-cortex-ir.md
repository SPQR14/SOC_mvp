# ADR-007: TRIBUNUS TheHive and Cortex for Incident Response

## Estado

Accepted

## Contexto

TRIBUNUS necesita gestionar casos, incidentes, evidencias e investigaciones, además de enriquecer indicadores con fuentes de Threat Intelligence.

## Decisión

Adoptar TheHive para la gestión de casos y Cortex para análisis y enriquecimiento.

## Consecuencias

- Las alertas relevantes de PRAETORIUM y VIGILES podrán proporcionar contexto y evidencias a los casos.
- Cortex podrá integrar analizadores y fuentes como VirusTotal, AlienVault OTX, AbuseIPDB, URLHaus y Shodan.
- Los casos deberán mantener identificador, severidad, estado, analista, evidencias y asociación de tenant cuando aplique.
- Las integraciones cloud y externas deberán proteger credenciales y registrar consultas.

## Alternativas Consideradas

- RTIR
- Jira
- ServiceNow

TheHive se eligió por su enfoque SOC y su integración con Cortex.
