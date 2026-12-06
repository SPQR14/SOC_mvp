# ADR-018: CONSILIUM Foundation Model API

## Estado

Accepted

## Contexto

CONSILIUM necesita modelos fundacionales para apoyar a OPTIO, EXPLORATOR, ARCHITECTUS, SCRIBA y TABULARIUS. Se decidió no implementar Ollama ni alojar localmente los modelos fundacionales. La estrategia será consumir un modelo mediante API.

La selección del proveedor, la ruta de servicio y el modelo siguen pendientes. Gemini 4 es un candidato preferente para evaluación si se selecciona GCP, pero no está aprobado. Los demás candidatos y sus riesgos se comparan en [Evaluación de modelos de IA](../../docs/evaluations/foundation-models.md).

## Decisión

- Consumir un modelo fundacional mediante API; no desplegar Ollama como runtime de inferencia.
- Mantener LangGraph como orquestador multiagente según ADR-010.
- Definir las skills de cada agente en la aplicación, incluyendo propósito, instrucciones, herramientas permitidas, fuentes de datos autorizadas, formato de entrada y salida, controles de aprobación y pruebas de evaluación.
- Mantener las skills independientes del proveedor para permitir comparar o cambiar el modelo sin cambiar la identidad funcional de los agentes.
- No seleccionar todavía proveedor, ruta de servicio, modelo fundacional, endpoint o versión.
- Esta decisión sustituye la decisión de runtime local documentada en ADR-009. ADR-009 se conserva como registro histórico.

### Integración con las Nubes de los Clientes

- La nube del cliente, la nube donde opera el SOC y el proveedor del modelo son decisiones relacionadas pero independientes.
- El modelo no tendrá acceso directo a las cuentas, proyectos, APIs o credenciales cloud del cliente. CONSILIUM consultará esas fuentes mediante conectores por tenant controlados por la aplicación.
- Cada conector deberá usar una identidad acotada al tenant y permisos mínimos; para la primera etapa, el acceso será de solo lectura. El conector y la aplicación limitarán los datos recuperados al alcance autorizado y enviarán al modelo solo el contexto mínimo necesario.
- Las solicitudes de herramientas generadas por el modelo son propuestas. La aplicación valida y ejecuta únicamente las operaciones autorizadas; no se exponen secretos al modelo. Las acciones de impacto en producción conservan aprobación humana.
- Si el endpoint del modelo pertenece a un proveedor distinto de la nube del cliente, los datos enviados pueden cruzar entre proveedores. Antes de habilitarlo por tenant se deben aprobar ubicación de procesamiento, residencia, retención, uso para entrenamiento, subprocesadores, contrato y egreso.
- Si un cliente prohíbe esa transferencia, se deberá usar una ruta de inferencia compatible con sus requisitos o mantener CONSILIUM deshabilitado para ese tenant hasta aprobar una alternativa. No se garantiza que un modelo específico esté disponible en todos los proveedores cloud.
- Para el MVP se recomienda un gateway de modelos en la nube operada por SPQR-INTELL, conectores aislados por tenant y una sola ruta de modelo/API. La selección de modelo y proveedor sigue pendiente.

## Consecuencias

- Las solicitudes enviadas a una API pueden transferir datos fuera del entorno operado por SPQR-INTELL. Antes de producción deben aprobarse clasificación y minimización de datos, residencia, retención, uso para entrenamiento, subprocesadores, contrato, seguridad y controles multi-tenant.
- El acceso a nubes de clientes requiere diseñar y auditar conectores, identidades delegadas, permisos por tenant, egreso y revocación de acceso.
- Se deberán medir costo total por caso, latencia, límites de consumo, disponibilidad y transferencia de datos con una carga representativa de los agentes.
- Los secretos de acceso a la API, el control de egreso, el versionado de modelos y el tratamiento de errores requieren diseño de implementación.
- No se dimensionará CASTRUM para GPU de inferencia local. Los recursos de la aplicación y el costo de consumo de API deben estimarse por separado.
- RAG continúa siendo obligatorio según ADR-011 para agentes que consulten conocimiento documental. La base vectorial y el modelo de embeddings continúan pendientes según ADR-012 y ADR-013; la selección de un modelo fundacional no resuelve esas decisiones.
- No se autorizan acciones destructivas autónomas ni cambios de producción sin aprobación humana.

## Alternativas Consideradas

- **Ollama autogestionado en cloud:** decisión anterior de ADR-009, reemplazada por esta ADR.
- **Elegir ahora un proveedor o modelo:** no seleccionado; requiere una evaluación comparativa y revisión de privacidad y residencia.
