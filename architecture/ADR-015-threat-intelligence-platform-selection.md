# ADR-015: TRIBUNUS / LEGATUS Threat Intelligence Platform Selection

## Estado

Pendiente

## Contexto

TRIBUNUS y LEGATUS utilizarán inteligencia de amenazas para enriquecer IOC, alertas e investigaciones. Las integraciones iniciales con fuentes como AlienVault OTX, VirusTotal, AbuseIPDB, URLHaus y Shodan están documentadas; la plataforma central de gestión de Threat Intelligence no está seleccionada.

## Decisión

No se ha seleccionado una Threat Intelligence Platform.

## Alternativas por Evaluar

- MISP
- OpenCTI
- Mantener inicialmente las integraciones directas de Cortex sin una plataforma central

## Criterios de Evaluación

- Integración con Cortex, TheHive, Shuffle y los agentes de CONSILIUM.
- Calidad, procedencia, ciclo de vida y validación de la inteligencia.
- Control de acceso y segregación por tenant.
- Costos y operación en AWS o GCP.
- Registro de consultas y restricciones para compartir inteligencia entre clientes.

## Consecuencias Mientras Permanezca Pendiente

- Las fuentes iniciales aprobadas no implican que MISP u OpenCTI estén aprobados.
- La selección debe considerar licencias, operación, privacidad y riesgo de contaminación entre tenants.
