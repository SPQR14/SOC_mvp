# CASTRUM: Respaldos y recuperación

## Estado

```text
Diseño pendiente
```

## Alcance

Definir cómo respaldar y recuperar los índices de PRAETORIUM, casos de TRIBUNUS, configuración, material criptográfico y demás datos persistentes de la plataforma.

## Requisitos y límites vigentes

- La estrategia operativa será Cloud First; la selección entre AWS y GCP sigue pendiente.
- Los datos respaldados pueden contener telemetría, evidencias y datos personales, por lo que aplican los controles de privacidad y retención.
- No hay un RPO/RTO final aprobado en este documento. CASTRUM usa como referencias de diseño un RPO máximo de 24 horas y un RTO de 4 horas; no son SLA ni se consideran alcanzados hasta definir el alcance por servicio y validarlos mediante pruebas de recuperación.
- La estimación de almacenamiento de respaldos, transferencia y recuperación debe mantenerse separada de la capacidad de datos activos y reflejar las copias, frecuencia y retención requeridas para esos objetivos.

## Temas por definir

- Alcance, frecuencia, retención y destinos de respaldos por componente.
- Cifrado, control de acceso, inmutabilidad y separación por tenant.
- Replicación entre zonas o regiones y costos de recuperación.
- Restauración granular, continuidad de servicio y eliminación de datos de clientes.
- Pruebas periódicas, evidencia de resultados y responsables de recuperación.

## Referencias

- [Technology Stack](../architecture/01-technology-stack.md)
- [Estrategia Cloud First](../architecture/adr/ADR-016-cloud-first-strategy.md)
- [Privacidad y protección de datos](../architecture/06-privacy-and-data-protection.md)
- [Almacenamiento](03-storage.md)