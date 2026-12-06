# CASTRUM: Redes y conectividad

## Estado

```text
Diseño pendiente
```

## Alcance

Definir la topología de red para los servicios de CASTRUM, las fuentes de telemetría y los conectores por tenant. Este documento no aprueba una topología específica de AWS o GCP.

## Decisiones vigentes

- La plataforma operativa será Cloud First; AWS y GCP siguen en evaluación según [ADR-016](../architecture/adr/ADR-016-cloud-first-strategy.md).
- El mecanismo de captura cloud para VIGILES depende del proveedor y sigue sujeto a evaluación y validación de cobertura.
- El acceso de CONSILIUM a entornos de clientes debe mediarse mediante conectores por tenant; el modelo no recibe credenciales ni accede directamente a las cuentas.

## Temas por definir

- VPC/VNet, subredes, zonas y rutas.
- Separación entre administración, servicios, datos e ingesta.
- Reglas de entrada y salida, conectividad privada y egreso a APIs.
- Identidad, alcance y ubicación de los conectores por tenant.
- Origen de tráfico y método de captura para VIGILES en cada entorno.

## Referencias

- [Topología de plataforma](01-platform-topology.md)
- [Arquitectura de referencia](../architecture/04-reference-architecture.md)
- [Privacidad y protección de datos](../architecture/06-privacy-and-data-protection.md)
- [Comparación de proveedores cloud](../docs/evaluations/cloud-provider-comparison-and-lfpdppp.md)