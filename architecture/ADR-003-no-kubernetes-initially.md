# ADR-003: CASTRUM No Kubernetes Initially

## Estado

Accepted

## Contexto

La plataforma se desplegará directamente en AWS o GCP, pero el despliegue cloud por sí solo no justifica introducir Kubernetes. El alcance inicial prioriza una base reproducible, segura y operable con el equipo disponible.

## Decisión

No utilizar Kubernetes en la implementación inicial. Docker Compose será el mecanismo de orquestación inicial, de acuerdo con ADR-002.

## Consecuencias

- La primera arquitectura cloud no dependerá de un clúster Kubernetes.
- Se reducen los componentes que deben desplegarse, protegerse y mantenerse inicialmente.
- K3s, Kubernetes y OpenShift permanecen como opciones de evolución, no como tecnologías aprobadas para el MVP.
- La necesidad de orquestación avanzada deberá justificarse con requisitos de disponibilidad, escalado, aislamiento u operación MSSP.

## Alternativas Consideradas

- K3s, Kubernetes y OpenShift: evaluación futura cuando exista una necesidad operativa demostrable.
