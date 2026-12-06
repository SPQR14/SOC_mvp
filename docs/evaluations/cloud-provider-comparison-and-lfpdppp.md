# Análisis Comparativo Cloud: AWS vs. GCP y Cumplimiento LFPDPPP

**Proyecto:** SPQR-INTELL (*Autonomous & AI-Native Security Operations Platform*)  
**Alcance:** Evaluación de infraestructura en la nube para el despliegue del stack SOC + SPECULATOR (Wazuh Agent), análisis de costos operativos e implicaciones jurídicas bajo la **Ley Federal de Protección de Datos Personales en Posesión de los Particulares (LFPDPPP)** en México.  
**Enfoque:** Imparcial, agnóstico a proveedores (*Cloud-Agnostic*) y alineado a modelo MSSP Multi-Tenant.

> La decisión vigente es adoptar una estrategia Cloud First para la primera plataforma operada por SPQR-INTELL. AWS y GCP son opciones candidatas; este análisis compara ambas, pero no selecciona al proveedor. Por separado, se evalúa ofrecer una modalidad on-premise a clientes con restricciones de nube; no está aprobada y no forma parte de esta comparación cloud.

> **Estado del dimensionamiento y los costos (revisión 05-dic-2026):** AWS y GCP siguen sin seleccionarse. Los importes estáticos de versiones anteriores no tienen una captura reproducible de calculadora, fecha de consulta ni desglose verificable de SKUs; se retiran como base de decisión. No se publica una cotización hasta fijar perfil, región, topología, almacenamiento, respaldos, transferencia y carga de API. Los volúmenes brutos calculados en este documento no son costos ni capacidad física de discos.

---

## 1. Resumen Ejecutivo

Dado que **SPQR-INTELL** está diseñado bajo una filosofía *Container-First* (Docker y Docker Compose) y utiliza componentes *Open Source* como OpenSearch, Wazuh, TheHive y Shuffle, la estrategia de CONSILIUM ahora contempla una API de modelo fundacional externa. Su proveedor y modelo siguen pendientes, por lo que la dependencia y los costos de IA deben compararse junto con los demás servicios cloud. ClickHouse se evalúa como evolución futura de PRAETORIUM y no forma parte del MVP inicial. La elección entre **Amazon Web Services (AWS)** y **Google Cloud Platform (GCP)** se reduce a tres factores críticos:

1. **Economía Unitaria (Unit Economics) para el modelo MSSP:** Costo de cómputo intensivo en RAM (principalmente OpenSearch en el MVP), consumo y transferencia de la API de modelo de CONSILIUM, y tráfico de red (VIGILES/ingesta).
2. **Soberanía y Residencia de Datos en México:** Evaluar regiones candidatas y ubicación de cada servicio, respaldo y API; la presencia de una región local no garantiza por sí sola que todos los datos permanezcan en México.
3. **Operabilidad y Escala:** Facilidad para automatizar el aprovisionamiento de nuevos *tenants* mediante Terraform.

---

## 2. Comparativa Técnica y de Costos Operativos (Sin Sesgos)

### 2.1. Cómputo y Memoria (PRAETORIUM, CONSILIUM y contenedores)

El cómputo debe contrastarse con los perfiles agregados de CASTRUM y distribuirse entre las cargas reales. La disponibilidad de familias, arquitectura de CPU y tamaños varía por región; no se asigna ventaja de costo a ningún proveedor antes de cotizar la misma carga y configuración.

| Criterio | Amazon Web Services (AWS) | Google Cloud Platform (GCP) | Validación necesaria |
| :--- | :--- | :--- | :--- |
| **Perfiles de VMs** | Seleccionar SKUs que cubran vCPU, RAM, CPU architecture y horas de operación del perfil. | Comparar tipos predefinidos y configuraciones personalizadas cuando estén disponibles para la región. | Comprobar SKU, cuotas, arquitectura de CPU y disponibilidad en la región candidata. |
| **Descuentos por compromiso** | No aplicar descuentos antes de justificar duración, uso constante y flexibilidad requerida. | No aplicar descuentos antes de justificar duración, uso constante y flexibilidad requerida. | Cotizar primero bajo demanda; presentar compromisos como escenario separado. |
| **Arquitectura de CPU** | Validar compatibilidad de imágenes y dependencias con x86_64 o ARM. | Validar compatibilidad de imágenes y dependencias con x86_64 o ARM. | Ejecutar pruebas de rendimiento y compatibilidad; no asumir porcentajes de ahorro ni equivalencia entre familias. |

### 2.2. Almacenamiento y Retención de Logs (365 días totales)

- **Hot/online (días 1–90):** comparar volúmenes de bloque por capacidad, IOPS, rendimiento, replicación, snapshots y disponibilidad regional. Evaluar EBS en AWS y Persistent Disk/Hyperdisk en GCP mediante las calculadoras y fichas vigentes; no se mantienen precios unitarios sin cotización reproducible.
- **Warm (días 91–180):** la clase de almacenamiento, el mecanismo de transición desde OpenSearch, el tiempo de consulta y el costo están pendientes de diseño. No asumir que esta capa es almacenamiento de objetos ni que puede consultarse directamente.
- **Archive (días 181–365):** comparar S3 Glacier y Cloud Storage Archive por duración mínima, recuperación, cargos de lectura/solicitudes, egreso y compatibilidad con los procedimientos de auditoría. No asumir que las clases de archivo ofrecen el mismo tiempo o costo de recuperación.
- La selección del servicio de cada tier debe incluir respaldos y recuperación por separado; los niveles de almacenamiento no reemplazan las copias de seguridad.

### 2.3. Red, Ingesta de SPECULATOR y VIGILES (NDR)

- **Egreso y tráfico entre zonas:** calcular por separado la transferencia de agentes, replicación de OpenSearch, consultas de usuarios, restauración de respaldos y llamadas a APIs. Las tarifas dependen de origen, destino, región, volumen, servicio y configuración; no se conserva una tarifa genérica por GB como estimación de proyecto.
- **Captura de tráfico cloud:** VPC Traffic Mirroring en AWS y Packet Mirroring en GCP son opciones futuras condicionadas al proveedor y a pruebas de cobertura. Antes de incorporarlas, confirmar disponibilidad regional, recursos asociados, volúmenes procesados y cargos aplicables con las fuentes vigentes.

### 2.4. Inferencia de CONSILIUM mediante API

La decisión vigente es consumir un modelo fundacional mediante API; no se desplegará Ollama ni se dimensionará un nodo de GPU para inferencia local. El proveedor, endpoint y modelo permanecen pendientes según ADR-018. Gemini 4 es candidato preferente a evaluar si se selecciona GCP, no una selección aprobada. Los modelos y sus ventajas y desventajas se comparan en [Evaluación de modelos de IA](foundation-models.md).

Para AWS y GCP se deben comparar, después de elegir proveedor, las rutas de API disponibles para el modelo candidato, su disponibilidad regional, tratamiento de datos, límites, latencia, costo por uso y egreso. No se debe asumir que el procesamiento o almacenamiento de una API ocurre en la misma región que CASTRUM.

---

## 3. Cumplimiento de la LFPDPPP (Marco Legal Mexicano)

Al operar **SPQR-INTELL** como plataforma SOC/MSSP para empresas en México, la relación jurídica bajo la **Ley Federal de Protección de Datos Personales en Posesión de los Particulares (LFPDPPP)** se estructura de la siguiente manera:

* **Cliente Empresarial = Responsable** (Art. 3 Fracc. XIV): Decide sobre el tratamiento de los datos de sus empleados, clientes y sistemas.
* **SPQR-INTELL (Su empresa) = Encargado** (Art. 3 Fracc. IX): Trata datos personales por cuenta del Responsable (direcciones IP, nombres de usuario, correos corporativos, rutas de archivos con nombres propios, logs de acceso).
* **Proveedor Cloud (AWS / GCP) = Sub-encargado / Tercero de Infraestructura** (Art. 14).

### Matriz de Cumplimiento Normativo: AWS vs. GCP

| Requisito Legal (LFPDPPP) | Implicación para SPQR-INTELL | Implementación en AWS | Implementación en GCP |
| :--- | :--- | :--- | :--- |
| **Soberanía y Transferencia de Datos**<br>*(Arts. 36 y 37)* | La ubicación de cada servicio, respaldo, registro operativo y API debe verificarse; la región de cómputo por sí sola no acredita que todos los datos permanezcan en México. | `mx-central-1` es una región candidata de AWS; el catálogo consultado indica que requiere habilitación (*opt-in*). Validar allí cada servicio y SKU requerido. | `northamerica-south1` es una región candidata según el documento; verificar su estado actual y disponibilidad de cada servicio/SKU en las fuentes oficiales antes de seleccionarla. |
| **Uso de APIs de modelos**<br>*(Arts. 12 y 36)* | Antes de enviar datos a una API se deben verificar el endpoint y región de procesamiento, retención, uso para entrenamiento, subprocesadores, contrato y medidas de seguridad. La ubicación de la instancia de CASTRUM no garantiza la residencia de los datos enviados a la API. | Validar para cada modelo candidato la ruta de servicio, región disponible, condiciones contractuales y transferencia de datos. No asumir que una API usada desde AWS procesa los datos en `mx-central-1`. | Validar para cada modelo candidato la ruta de servicio, región disponible, condiciones contractuales y transferencia de datos. Gemini 4 es solo candidato de evaluación y no garantiza por sí mismo procesamiento en `northamerica-south1`. |
| **Medidas de Seguridad Técnicas**<br>*(Art. 19)* | Exige medidas administrativas, técnicas y físicas para evitar pérdida, alteración o acceso no autorizado, acordes al riesgo y desarrollo tecnológico. | Cumplimiento **ISO 27001, SOC 2 Type II**. Uso de **AWS KMS (CMEK)** para que el cliente o SPQR-INTELL controlen las llaves de cifrado. | Cumplimiento **ISO 27001, SOC 2 Type II**. Uso de **Cloud KMS (CMEK)** con cifrado en reposo por defecto en todos los discos y buckets. |
| **Deber de Confidencialidad y Disociación**<br>*(Arts. 3 Fracc. VIII y 21)* | Obligación de guardar secreto profesional incluso tras terminar el contrato y anonimizar datos cuando sea posible. | Aislamiento por VPC/Subredes, IAM granular y un pipeline de tratamiento de datos que deberá definirse y validarse antes de indexar. Vector es solo un candidato de evaluación futura; no se presupone que esté seleccionado ni que por sí mismo satisfaga este control. | Aislamiento por Proyectos/VPC Service Controls, IAM granular y un pipeline de tratamiento de datos que deberá definirse y validarse. Vector es solo un candidato de evaluación futura; no se presupone que esté seleccionado ni que por sí mismo satisfaga este control. |
| **Derechos ARCO, Bloqueo y Cancelación**<br>*(Arts. 3 Fracc. III, 11 y 25)* | Al terminar la relación con un cliente o ante solicitud de cancelación de un titular, los datos deben pasar a **bloqueo** (conservación sin uso activo por plazo legal) y luego suprimirse. | Políticas **ISM en OpenSearch** + **S3 Object Lock / Lifecycle Policies** para bloqueo inmutable y purga automatizada certificable. | Políticas **ISM en OpenSearch** + **Cloud Storage Bucket Lock / Retention Policies** para bloqueo y borrado automático. |
| **Notificación de Vulneraciones**<br>*(Art. 20)* | Si la infraestructura del SOC sufre una brecha que afecte datos personales, debe notificarse de inmediato al Responsable. | **AWS CloudTrail + GuardDuty** (monitoreo interno del plano de control) para auditoría forense inmediata. | **Cloud Audit Logs + Security Command Center** para trazabilidad completa de accesos administrativos. |

---

## 4. Dimensionamiento y costos comparativos

El escenario siguiente sirve para hacer explícitas las entradas; no representa una arquitectura desplegada ni una cotización.

### 4.1. Entradas del escenario

| Entrada | Valor o método actual | Estado |
| :--- | :--- | :--- |
| Clientes y endpoints piloto | 5 clientes; aproximadamente 500 endpoints Windows | Referencia que debe confirmarse con el alcance del piloto. |
| Ingesta promedio | 50 GB/día de datos brutos | Supuesto del escenario; medir en el piloto y obtener también picos y distribución por fuente. |
| Retención de telemetría | 365 días desde la ingesta: 90 hot, 90 warm y 185 archive | Línea base operativa por tenant, sujeta a la política legal y contractual aprobada. |
| Crecimiento de ingesta | Tasa mensual `g` | Sin valor aprobado; medir y proyectar por tenant. No asumir crecimiento cero en capacidad de producción. |
| Réplicas de índice | Comparar `r=0` y `r=1` como sensibilidad | No es una decisión de disponibilidad. Una réplica adicional aumenta la copia bruta de los datos indexados; su distribución depende del número de nodos y la topología. |
| Factor físico de índice | Relación entre bytes almacenados en OpenSearch y bytes brutos recibidos | Pendiente de medir con una muestra representativa; incluir mappings, metadatos, segmentos, compresión y configuración del índice. |
| Reserva operativa | Watermarks, reindexación, recuperación y crecimiento durante mantenimiento | Pendiente de definir con pruebas; no se considera capacidad utilizable de datos. |
| Respaldos y recuperación | Destino separado; RPO de referencia de 24 horas y RTO de referencia de 4 horas | Los objetivos son referencias de CASTRUM, no SLA aprobados. Modelar volumen, frecuencia, retención y velocidad de restauración aparte. |
| CONSILIUM | Modelo externo por API; concurrencia, solicitudes/minuto y tokens de entrada/salida pendientes | No dimensionar GPU local. Dimensionar por separado la aplicación LangGraph y cotizar la API al seleccionar proveedor, modelo, endpoint y región. |
| VIGILES | Sensores y recursos de captura no desglosados en el escenario de costos | Estimar por cliente y topología de captura; validar por separado los perfiles de sensores y la disponibilidad cloud. |

Para los tiers que permanezcan indexados en OpenSearch, estimar al menos `volumen bruto retenido × (1 + r) × factor físico de índice + reserva operativa`. El factor físico debe medirse y el crecimiento debe proyectarse a partir de datos observados. Para warm/archive en otro backend, calcular la durabilidad, copias, recuperación y cargos de ese servicio por separado. Los respaldos, la evidencia de casos y los datos operativos también se suman aparte; no asumir que usan las mismas réplicas o el mismo backend que OpenSearch.

Los volúmenes brutos de referencia —en unidades decimales, con 1 TB = 1,000 GB— son:

| Tier | Días | Datos brutos a 50 GB/día |
| :--- | ---: | ---: |
| Hot/online | 90 | 4.50 TB |
| Warm | 90 | 4.50 TB |
| Archive | 185 | 9.25 TB |
| **Total** | **365** | **18.25 TB** |

La cifra de 18.25 TB solo representa telemetría bruta retenida. No incluye réplicas, expansión de índices, margen de operación, respaldos, evidencia de casos, logs operativos, crecimiento ni el volumen físico que resulte de la compresión. Las calculadoras de los proveedores pueden usar GB/GiB y TB/TiB; convertir las unidades de manera explícita antes de comparar.

### 4.2. Conciliación con los perfiles de CASTRUM

Los perfiles de CASTRUM son referencias agregadas para el entorno, no tamaños por nodo ni una confirmación de capacidad de retención. El perfil MSSP inicial indica 32 vCPU, 128 GB de RAM y 4 TB de disco. La estimación preliminar anterior proponía dos nodos OpenSearch de 16 vCPU/64 GB cada uno y un nodo Core SOC de 8 vCPU/32 GB: en conjunto son 40 vCPU y 160 GB, antes de contar VIGILES y CONSILIUM. Si las capacidades se cargan al mismo entorno CASTRUM, exceden en 8 vCPU y 32 GB la referencia MSSP; requieren una distribución y una justificación de capacidad explícitas.

La cifra anterior de 5 TB para OpenSearch no aclara si es por nodo o para todo el clúster; además, la propuesta separaba otros 500 GB para Core SOC sin aclarar si el almacenamiento era parte del perfil CASTRUM o volúmenes de datos independientes. Si ambos se sumaran al entorno, serían 5.5 TB frente a los 4 TB de disco de referencia MSSP, pero esa comparación requiere aclarar qué incluye cada cifra. Si los 5 TB son totales del clúster, los 4.5 TB brutos de 90 días hot ocuparían el 90% antes de réplicas, índices y reserva operativa; con una réplica, el dato bruto para ese tier sería aproximadamente 9 TB. Por lo tanto, los 5 TB no se consideran un dimensionamiento aprobado ni suficiente para producción. Si warm también se conserva en OpenSearch, el volumen bruto de ambos tiers suma 9 TB antes de esos factores.

Los discos de los perfiles de CASTRUM no sustituyen el cálculo de almacenamiento persistente. El tamaño y la ubicación de volúmenes de datos, snapshots y respaldos deben determinarse con los parámetros anteriores y mantenerse separados cuando lo requiera la recuperación.

### 4.3. Estado de costos, regiones y fuentes

Los importes mensuales anteriores se retiran: no contaban con fecha de consulta, cotización reproducible, desglose de SKU ni supuestos homogéneos de réplica, rendimiento, respaldo y egreso. Al **05-dic-2026** no hay un costo mensual validado para AWS ni GCP, y no se generó una cotización en las calculadoras oficiales.

| Rubro a cotizar | Entradas mínimas para una estimación comparable | Estado |
| :--- | :--- | :--- |
| Cómputo | Perfil CASTRUM, cantidad y tamaño de nodos, SKU, región, sistema operativo, horas y descuentos por compromiso | Pendiente; cotizar el mismo escenario en ambos proveedores. |
| Disco e índices | GB/GiB provisionados, clase, IOPS, rendimiento, factor físico medido, réplicas y reserva | Pendiente; los 5 TB preliminares quedan descartados como sizing aprobado. |
| Warm, archive y respaldos | Capacidad mensual por tier, solicitudes, recuperación, copias, retención y restauración | Pendiente; servicios y tiers no seleccionados. |
| Red y captura | Ingesta, replicación entre zonas, consultas, restauración, egreso, balanceadores y tráfico espejo | Pendiente; el valor anterior de 1.5 TB/mes de egreso no está validado. |
| API de modelo | Proveedor/modelo, región, solicitudes, concurrencia, tokens de entrada/salida, límites y reintentos | Pendiente de ADR-018; no incluido en cómputo de inferencia local. |
| **Total mensual** | Todos los rubros anteriores, impuestos y soporte aplicable | **No disponible; no usar importes anteriores para elegir proveedor.** |

Fuentes oficiales revisadas el **05-dic-2026** para preparar la siguiente cotización:

- AWS: [Pricing Calculator](https://calculator.aws/#/), [regiones](https://docs.aws.amazon.com/global-infrastructure/latest/regions/aws-regions.html) y [servicios disponibles por región](https://aws.amazon.com/about-aws/global-infrastructure/regional-product-services/). El catálogo de regiones consultado enumera `mx-central-1` con tres zonas y estado de habilitación *opt-in required*; se debe habilitar en la cuenta y confirmar cada SKU/servicio en la matriz regional vigente.
- GCP: [Pricing Calculator](https://cloud.google.com/products/calculator), [ubicaciones](https://cloud.google.com/about/locations) y [regiones y zonas de Compute Engine](https://cloud.google.com/compute/docs/regions-zones). La página de ubicaciones indica última actualización el 27-mar-2026; se consultó el 05-dic-2026. `northamerica-south1` se conserva como región candidata del análisis, no como confirmación de que todos los servicios, series o endpoints estén disponibles allí.
- La ubicación de una región no prueba por sí sola la residencia de cada dato. Confirmar por servicio el procesamiento, respaldos, logs operativos, plano de control, transferencias y endpoint de modelo antes de aprobar residencia o cumplimiento.

En cada estimación futura se registrarán fecha, región, fuente/exportación o ID de cotización, SKUs, uso mensual, unidades, rendimiento provisionado, réplicas, respaldos, tráfico, descuentos y exclusiones. Las páginas de precios y la disponibilidad regional son variables y deberán volver a consultarse antes de la selección y del aprovisionamiento.

Vector y Redpanda no forman parte del stack aprobado ni del MVP. Si se evalúan posteriormente, añadir sus recursos, almacenamiento, red y operación a una nueva cotización; no incluirlos en el escenario base.

---

## 5. Criterios para la selección y estrategia de portabilidad

No se declara un ganador financiero ni se recomienda actualmente GCP o AWS. La recomendación anterior a favor de GCP se retira porque no está respaldada por una cotización reproducible y no considera el almacenamiento real, las réplicas, los respaldos ni el costo de la API. La selección permanece pendiente hasta comparar el mismo perfil, carga, retención, recuperación, condiciones regionales y servicios en ambos proveedores.

La selección deberá considerar:

- Costos de cómputo, almacenamiento, rendimiento, réplicas, respaldos, recuperación, red y APIs, con fecha y fuente.
- Disponibilidad por región de cada SKU y servicio requerido, cuotas y necesidad de habilitar la región.
- Residencia y tratamiento de los datos, incluidas copias, telemetría de servicio y APIs externas.
- Pruebas de carga con mediciones promedio y pico para telemetría, consultas, sensores y CONSILIUM.
- Validación de los perfiles de CASTRUM y de los objetivos de recuperación mediante pruebas.

### Estrategia de Portabilidad Cloud

- Utilizar **Terraform**, aprobado como herramienta de infraestructura como código, para hacer reproducible la definición de infraestructura. El despliegue inicial de contenedores se mantiene en **Docker Compose**; K3s no forma parte del MVP, de acuerdo con ADR-003.
- La portabilidad entre AWS y GCP es una meta de diseño, no una garantía de migración automática ni un compromiso de tiempo. No se promete una migración en menos de 48 horas. Cualquier objetivo de tiempo deberá fijarse después de definir el alcance —servicios, datos, interrupción tolerable y RPO— y validarse mediante un ejercicio representativo que incluya recursos específicos del proveedor, identidad, redes, estado de Terraform, transferencia de datos, costos, corte y recuperación. La selección de AWS o GCP sigue pendiente.
- Vector y Redpanda se mantienen como candidatos de evaluación futura, no como dependencias del escenario base. Evaluar Vector si se requiere unificar el procesamiento de telemetría o enrutarla a varios destinos. Evaluar Redpanda solo si las mediciones justifican buffering durable, replay o consumidores independientes; el promedio estimado de 50 GB diarios no basta por sí solo. Antes de incorporarlos, validar integración con Wazuh/OpenSearch, picos, pérdida tolerable, latencia, recursos, respaldos, alta disponibilidad y costo.