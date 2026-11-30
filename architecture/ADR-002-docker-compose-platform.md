# ADR-002: CASTRUM Docker Compose Platform

## Estado

Accepted

## Contexto

SPQR-INTELL necesita despliegues reproducibles y sencillos de operar en AWS o GCP. El stack inicial está compuesto principalmente por servicios contenedorizables y no requiere orquestación distribuida desde la primera etapa.

## Decisión

Utilizar Docker y Docker Compose como plataforma de contenedores inicial. Docker Compose administrará servicios, redes y volúmenes del despliegue base.

## Consecuencias

- Los servicios de la plataforma se empaquetarán y desplegarán mediante contenedores cuando sea viable.
- Las configuraciones de Compose deberán versionarse y documentarse.
- La solución inicial puede operar sobre una o varias instancias de cómputo cloud, según la arquitectura final.
- La adopción de otro orquestador requerirá una necesidad demostrable y una decisión arquitectónica posterior.
- Kubernetes, K3s y OpenShift quedan fuera del alcance inicial.

## Alternativas Consideradas

- Kubernetes, K3s y OpenShift: pospuestos por su complejidad operativa inicial.
