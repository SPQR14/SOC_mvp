# Evaluación de modelos fundacionales para CONSILIUM

## Propósito y estado

Este documento compara candidatos para la estrategia aprobada de consumir un modelo fundacional mediante API. **No selecciona un proveedor, endpoint ni modelo.** Gemini 4 es el candidato preferente para una prueba inicial si GCP resulta seleccionado, pero esa preferencia no equivale a aprobación.

Los nombres y capacidades de catálogo se consultaron el 5 de diciembre de 2026. Deben verificarse de nuevo antes de una decisión, contrato o despliegue. Los precios no se fijan aquí porque dependen del modelo, endpoint, región, volumen, entradas/salidas, caché y condiciones comerciales.

La selección de modelo fundacional es independiente de RAG: el almacenamiento vectorial y el modelo de embeddings siguen pendientes en ADR-012 y ADR-013.

## Candidatos comparados

| Opción | Ventajas potenciales para SPQR-INTELL | Desventajas y riesgos para el proyecto | Uso que conviene evaluar |
|---|---|---|---|
| **Google Gemini 4 Neon**; Gemini 4 Carbon para razonamiento más exigente | Neon está presentado por Google para flujos agénticos y tareas complejas; la familia ofrece contexto extenso y capacidades multimodales. Tiene alineación potencial con la preferencia actual por GCP. Carbon puede servir como escalamiento para investigaciones complejas. | La ventaja de integración con GCP depende de seleccionar GCP y de la ruta API. Se deben validar disponibilidad regional, tratamiento de datos, cuotas, costo y dependencia del ecosistema Google. Una ventana de contexto grande no sustituye a RAG ni al control de acceso. | **Candidato preferente a prueba**, condicionado a la selección de GCP. Probar Neon como línea base y Carbon solo para casos que justifiquen mayor razonamiento. |
| **Anthropic Claude Sonnet 5.5**; Claude Fable 5.2 para tareas exigentes | Sonnet combina velocidad y capacidad, con uso de herramientas y soporte multilingüe según el catálogo oficial. Fable se orienta a razonamiento exigente y flujos agénticos prolongados. Puede compararse aunque se elija GCP. | Añade una dependencia de proveedor distinta a GCP si se consume directamente. La región, retención, condiciones de tratamiento, disponibilidad, límites y costo deben validarse para el contrato y endpoint elegidos. | Compararlo con Gemini y OpenAI en investigación, llamadas a herramientas, uso de fuentes RAG y generación de reportes. |
| **OpenAI GPT-6.2 Sol**; GPT-6.2 Astra para razonamiento complejo | Sol se presenta como modelo general para trabajo cotidiano y agentes; Astra para razonamiento y programación complejos. El catálogo documenta soporte para herramientas y modelos de API. | La dependencia de OpenAI y la ruta de servicio deben evaluarse frente a GCP; revisar límites, costos por tarea, residencia, retención y uso de datos. El modelo de mayor capacidad puede no ser costo-efectivo para triage de alto volumen. | Comparar Sol como modelo base y Astra como escalamiento para casos complejos o ingeniería de detecciones. |
| **Mistral Large 4** | Mistral lo presenta para tareas agénticas, programación y ciberseguridad. Aporta una alternativa adicional para comparar y evita limitar la evaluación a los tres proveedores principales. | El ajuste a español de México, logs, detecciones Sigma, llamadas a herramientas, regiones, condiciones de privacidad, disponibilidad y costos debe medirse; no asumir paridad por la descripción del proveedor. | Incluirlo como retador en la evaluación comparativa si se desea una alternativa adicional y su endpoint cumple los requisitos de datos. |

## Ruta de consumo de la API

La selección del modelo no determina cómo se consumirá su API. Se deben comparar la API directa del proveedor del modelo y, si el proveedor cloud elegido lo permite, la ruta administrada de ese proveedor:

| Ruta | Ventaja potencial | Desventaja o riesgo | Estado |
|---|---|---|---|
| API directa del proveedor del modelo | Acceso directo a los modelos y funciones que publica el proveedor. | Contratos, identidad, facturación, residencia y operación pueden quedar separados del proveedor cloud de CASTRUM. Deben revisarse para el endpoint concreto. | Por evaluar |
| AWS Bedrock | Podría integrar el consumo con la cuenta y operación AWS si AWS resulta elegido y el modelo está disponible en una región adecuada. | La disponibilidad de modelos, funciones, precios y residencia depende del endpoint y región; no se debe asumir paridad con la API directa. | Por evaluar |
| Google Vertex AI | Podría integrar el consumo con la cuenta y operación GCP si GCP resulta elegido y el modelo está disponible en una región adecuada. | La disponibilidad de modelos, funciones, precios y residencia depende del endpoint y región; no se debe asumir paridad con la API directa. | Por evaluar |

Las rutas administradas no son modelos fundacionales y no se consideran aprobadas. La selección de la API deberá verificar compatibilidad con el modelo y las skills, condiciones de tratamiento de datos, límites, disponibilidad regional y costo.

## Integración con la Nube del Cliente

El modelo no debe conectarse directamente a la cuenta cloud del cliente ni recibir sus credenciales. CONSILIUM debe mediar el acceso mediante un conector por tenant, con identidad y permisos mínimos. El conector consulta únicamente las fuentes autorizadas; la aplicación filtra y minimiza el contexto antes de enviarlo a la API del modelo. Las llamadas a herramientas del modelo no ejecutan acciones por sí mismas: la aplicación valida la autorización y las acciones sensibles requieren aprobación humana.

La nube del cliente puede ser distinta de la nube de SPQR-INTELL y de la que aloja el modelo. Por ello, elegir Gemini no obliga a que los clientes usen GCP, pero el contexto enviado a Gemini puede salir de AWS u otra nube y cruzar a Google. La región del SOC no garantiza por sí sola la residencia de los datos procesados por el modelo.

| Patrón | Ventaja potencial | Desventaja o condición | Cuándo conviene |
|---|---|---|---|
| Gateway de modelos central en la nube operada por SPQR-INTELL y conectores por tenant | Operación, control de skills, evaluación y auditoría centralizados; desacopla los conectores del proveedor del modelo. | Los datos autorizados del cliente pueden salir de su nube. Se deben aprobar egreso, residencia, contrato, aislamiento multi-tenant y tratamiento con el proveedor del modelo. | Ruta inicial del MVP cuando cada cliente autorice el procesamiento externo y los controles estén validados. |
| API de modelo en la misma nube elegida para el cliente | Puede alinear identidad, conectividad, facturación y controles cloud con el entorno del cliente. | La disponibilidad de modelos y endpoints varía; no se debe asumir que Gemini está disponible en AWS Bedrock ni que todos los modelos tienen las mismas condiciones en Vertex AI. | Clientes con requisitos de alineación cloud o residencia que deban cumplirse por tenant; seleccionar un modelo disponible y aprobado para esa ruta. |
| Gemini por una ruta de Google para un cliente en AWS | Permite mantener Gemini como candidato aunque la telemetría y los recursos del cliente estén en AWS. | Es una integración entre proveedores: el contexto enviado a la API deja AWS. Requiere validar endpoint, región, contrato, egreso y tratamiento de datos; no satisface una política que prohíba esa transferencia. | Solo cuando el cliente y SPQR-INTELL aprueben explícitamente el flujo de datos entre nubes. |

Para el MVP, la recomendación es implementar un gateway central y conectores por tenant, comenzar con acceso de solo lectura y habilitar la función únicamente para tenants cuya política permita la ruta de datos elegida. Si un cliente no permite el procesamiento externo requerido, CONSILIUM debe permanecer deshabilitado para ese tenant hasta aprobar una ruta compatible.

## Skills por agente

Se recomienda tratar cada skill como una definición controlada por la aplicación y portable entre proveedores. Debe especificar el propósito del agente, las instrucciones, las herramientas explícitamente permitidas, el alcance de datos, el formato de respuesta, las condiciones de aprobación humana y sus pruebas. Los permisos efectivos deben aplicarse fuera del modelo; una instrucción en el prompt no es un control de autorización.

| Agente | Enfoque principal de evaluación |
|---|---|
| **OPTIO** | Clasificación y priorización consistentes, latencia y costo por alerta. |
| **EXPLORATOR** | Razonamiento sobre evidencia, generación de hipótesis y consultas, referencias verificables y resistencia a instrucciones maliciosas en datos. |
| **ARCHITECTUS** | Calidad de reglas Sigma, detección de errores, formato estructurado y explicación de falsos positivos; las reglas generadas requieren revisión. |
| **SCRIBA** | Exactitud, tono, español de México, consistencia entre hechos y reporte, y trazabilidad de las fuentes. |
| **TABULARIUS** | Calidad de recuperación y citas, respeto del alcance autorizado por tenant y rechazo de respuestas sin evidencia suficiente. La evaluación depende de cerrar ADR-012 y ADR-013. |

## Método recomendado de selección

1. Construir un conjunto de pruebas sanitizado y representativo: alertas, eventos, reglas Sigma, procedimientos, consultas e investigaciones en español e inglés.
2. Evaluar las mismas skills, herramientas y entradas en cada API candidata; registrar precisión, citas correctas, errores, latencia, tokens y costo estimado por caso.
3. Medir llamadas de herramientas, salidas estructuradas, manejo de fallos y comportamiento ante instrucciones maliciosas insertadas en documentos o eventos.
4. Verificar contratos y condiciones de datos del endpoint concreto: región de procesamiento, retención, entrenamiento, subprocesadores, cifrado, eliminación y controles de acceso.
5. Hacer una prueba acotada con información sintética o aprobada antes de enviar telemetría real de clientes.
6. Aprobar modelo, endpoint, presupuesto, política de datos y plan de cambio o salida mediante una decisión arquitectónica posterior.

Para el MVP se recomienda iniciar con **un solo modelo de API** para establecer una línea base. El enrutamiento a modelos distintos por agente se evaluaría después, con resultados y costos medidos.

## Fuentes oficiales consultadas

- [OpenAI — catálogo de modelos API](https://developers.openai.com/api/docs/models)
- [Anthropic — catálogo de modelos Claude](https://platform.claude.com/docs/en/models/overview)
- [Google — catálogo de modelos Gemini](https://aistudio.google.com/docs/models)
- [Mistral — catálogo de modelos](https://docs.mistral.ai/models)
