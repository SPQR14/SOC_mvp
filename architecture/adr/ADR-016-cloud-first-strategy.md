# ADR-016: CASTRUM Cloud First Strategy

## Estado

Accepted

## Contexto

La estrategia anterior proponía iniciar la plataforma en infraestructura local y migrarla después a la nube. Tras una decisión interna, ese recorrido deja de ser el objetivo: SPQR-INTELL se desplegará directamente en un entorno cloud.

AWS y Google Cloud Platform (GCP) son las opciones candidatas. La decisión actual no selecciona a uno de los dos proveedores; esa selección requiere una evaluación técnica, operativa, económica y regulatoria.

## Decisión

- Adoptar Cloud First: la primera implementación operativa se realizará en AWS o GCP.
- No requerir una plataforma local como etapa previa ni como destino de la primera implementación operada por SPQR-INTELL.
- Mantener una arquitectura portable entre AWS y GCP y evitar servicios propietarios como dependencias críticas cuando exista una alternativa viable.
- Permitir entornos locales para desarrollo, pruebas y laboratorios, sin considerarlos la plataforma operativa inicial.
- Registrar la selección del proveedor y los servicios gestionados en una decisión arquitectónica posterior.

## Aclaración de alcance

Esta decisión define dónde se desplegará inicialmente la plataforma operada por SPQR-INTELL. No decide si se ofrecerá una instalación on-premise en la infraestructura de clientes con restricciones de nube. Esa modalidad está en evaluación y, si avanza, deberá documentarse mediante una decisión arquitectónica independiente que cubra soporte, actualización, conectividad, seguridad, tratamiento y egreso de datos, dependencia de APIs externas —incluida la API de modelo de CONSILIUM—, posibilidad de deshabilitar capacidades por tenant, respaldo, recuperación y responsabilidades del cliente y del proveedor.

## Consecuencias

- La fundación de plataforma, redes, identidad y acceso, seguridad, almacenamiento, respaldos, observabilidad y costos deberá diseñarse desde el inicio para el proveedor seleccionado.
- La validación funcional y de rendimiento deberá ejecutarse en AWS o GCP, no depender únicamente de pruebas locales.
- La selección del proveedor debe considerar residencia de datos, controles de seguridad, costos de cómputo y transferencia, servicios disponibles y experiencia operativa.
- La estrategia de contenedores e infraestructura como código se mantiene para facilitar la portabilidad; no implica que la migración entre proveedores sea automática o inmediata.
- Los servicios administrados de AWS o GCP podrán utilizarse cuando aporten valor y sus dependencias y costos queden documentados.

## Alternativas Consideradas

### Local First y migración posterior

Descartada porque se decidió iniciar directamente en la nube.

### Elegir AWS o GCP en esta decisión

No seleccionada. La evaluación comparativa se documenta en `03-cloud-provider-selection-aws-gcp.md`; el proveedor se decidirá cuando se comparen requisitos y validaciones.
