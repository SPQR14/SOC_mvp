# ADR-009: CONSILIUM Ollama Self-Hosted in Cloud

## Estado

Superseded by ADR-018

## Contexto

CONSILIUM necesita inferencia para asistir triage, hunting, detección y reporting, manteniendo control sobre los datos de seguridad. La decisión Cloud First ubica la infraestructura de cómputo en AWS o GCP; “local” en este ADR se refiere a inferencia autogestionada por SPQR-INTELL y no a una plataforma SOC on-premise.

## Decisión

Utilizar Ollama como runtime autogestionado de modelos, desplegado en infraestructura cloud controlada por SPQR-INTELL. No enviar telemetría a APIs de modelos de terceros como dependencia inicial.

## Consecuencias

- El cómputo, almacenamiento y transferencia cloud generan costos, aunque no existan cargos por llamada a una API de modelo externa.
- Los datos permanecen dentro del entorno controlado de la plataforma, sujeto a la región y configuración del proveedor.
- La selección y dimensionamiento de modelos debe considerar RAM, GPU, concurrencia, latencia y perfiles de carga.
- Toda recomendación de IA estará sujeta a trazabilidad y supervisión humana; no se autoriza ejecución destructiva autónoma.

## Alternativas Consideradas

- AWS Bedrock
- Google Vertex AI
- OpenAI API

Podrán evaluarse posteriormente si los requisitos de privacidad, residencia, seguridad y costo lo permiten.
