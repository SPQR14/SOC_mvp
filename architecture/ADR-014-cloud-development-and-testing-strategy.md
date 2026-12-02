# ADR-014: CASTRUM Cloud Development and Testing Strategy

## Estado

Pendiente

## Contexto

ADR-016 establece Cloud First: la primera implementación operativa será en AWS o GCP. Aún debe definirse cómo separar desarrollo, pruebas, staging y producción, y qué controles de costos y acceso se aplicarán a cada entorno.

## Decisión

La estrategia concreta de desarrollo y pruebas cloud permanece pendiente.

## Alternativas por Evaluar

- Cuentas o proyectos cloud separados por entorno.
- Aislamiento mediante cuentas/proyectos y redes dentro de un mismo proveedor.
- Emuladores locales de servicios cloud para pruebas limitadas.
- Validación de integración y rendimiento en recursos cloud reales.

## Criterios de Evaluación

- Aislamiento de identidad, datos, redes y secretos.
- Costo de entornos no productivos y límites presupuestarios.
- Fidelidad de pruebas frente a los servicios reales.
- Automatización de creación y destrucción de entornos.
- Requisitos de validación de seguridad, rendimiento y recuperación.

## Consecuencias Mientras Permanezca Pendiente

- No se asume que un emulador sustituya la validación en AWS o GCP.
- La plataforma operativa inicial y las pruebas de aceptación deberán ejecutarse en cloud conforme a ADR-016.
