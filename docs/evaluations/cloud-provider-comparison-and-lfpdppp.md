# Análisis Comparativo Cloud: AWS vs. GCP y Cumplimiento LFPDPPP

**Proyecto:** SPQR-INTELL (*Autonomous & AI-Native Security Operations Platform*)  
**Alcance:** Evaluación de infraestructura en la nube para el despliegue del stack SOC + SPECULATOR (Wazuh Agent), análisis de costos operativos e implicaciones jurídicas bajo la **Ley Federal de Protección de Datos Personales en Posesión de los Particulares (LFPDPPP)** en México.  
**Enfoque:** Imparcial, agnóstico a proveedores (*Cloud-Agnostic*) y alineado a modelo MSSP Multi-Tenant.

> La decisión vigente es adoptar una estrategia Cloud First. AWS y GCP son opciones candidatas; este análisis compara ambas, pero no selecciona al proveedor. La infraestructura local no es el entorno inicial de despliegue.

---

## 1. Resumen Ejecutivo

Dado que **SPQR-INTELL** está diseñado bajo una filosofía *Container-First* (Docker y Docker Compose) y utiliza componentes *Open Source* como OpenSearch, Wazuh, TheHive y Shuffle, la estrategia de CONSILIUM ahora contempla una API de modelo fundacional externa. Su proveedor y modelo siguen pendientes, por lo que la dependencia y los costos de IA deben compararse junto con los demás servicios cloud. ClickHouse se evalúa como evolución futura de PRAETORIUM y no forma parte del MVP inicial. La elección entre **Amazon Web Services (AWS)** y **Google Cloud Platform (GCP)** se reduce a tres factores críticos:

1. **Economía Unitaria (Unit Economics) para el modelo MSSP:** Costo de cómputo intensivo en RAM (principalmente OpenSearch en el MVP), consumo y transferencia de la API de modelo de CONSILIUM, y tráfico de red (VIGILES/ingesta).
2. **Soberanía y Residencia de Datos en México:** Disponibilidad de regiones locales en Querétaro para evitar transferencias internacionales innecesarias.
3. **Operabilidad y Escala:** Facilidad para automatizar el aprovisionamiento de nuevos *tenants* mediante Terraform.

---

## 2. Comparativa Técnica y de Costos Operativos (Sin Sesgos)

### 2.1. Cómputo y Memoria (OpenSearch, ClickHouse y Contenedores)
El núcleo de almacenamiento y búsqueda de logs de PRAETORIUM demanda altas cantidades de memoria RAM y almacenamiento NVMe de alto rendimiento.

| Criterio | Amazon Web Services (AWS) | Google Cloud Platform (GCP) | Ventaja Operativa |
| :--- | :--- | :--- | :--- |
| **Dimensionamiento de VMs** | Instancias con tamaños fijos (ej. `r6i.2xlarge`, `r7g.2xlarge`). Si necesitas 48 GB de RAM, debes pagar la instancia de 64 GB. | **Custom Machine Types** (N2/E2/T2D): permite asignar exactamente los vCPU y GB de RAM requeridos (ej. 10 vCPU y 48 GB RAM). | **GCP** (Evita desperdicio de presupuesto en etapas iniciales). |
| **Descuentos por Compromiso** | *Compute Savings Plans* (hasta 40–50% de ahorro a 1 o 3 años), flexibles entre familias de instancias. | *Committed Use Discounts (CUDs)* flexibles por recurso (vCPU/RAM) sin atarse a un tipo de máquina específico. | **Empate** (Ambos ofrecen esquemas sólidos de ahorro). |
| **Procesadores ARM (Costo/Rendimiento)** | **AWS Graviton3/4** ofrece hasta 20–30% mejor relación precio/rendimiento para contenedores Linux, OpenSearch y ClickHouse. | **GCP Tau T2A / Axion** ofrece buen rendimiento ARM, pero con menor disponibilidad regional que Graviton. | **AWS** (Madurez del ecosistema ARM). |

### 2.2. Almacenamiento y Retención de Logs (365 días totales)
* **Almacenamiento caliente (hot/online, días 1–90):**
  * **AWS EBS gp3:** Permite desacoplar IOPS y *throughput* del tamaño del disco (~$0.08 USD/GB-mes base), ideal para picos de indexación en OpenSearch.
  * **GCP Hyperdisk / Persistent Disk SSD:** Rendimiento muy estable con redimensionamiento en caliente sin degradación, aunque ligeramente más costoso por GB (~$0.10–$0.17 USD/GB-mes según tier).
* **Almacenamiento warm (días 91–180):** El periodo cubre los 90 días siguientes al tier hot. El servicio cloud y su costo deberán evaluarse al seleccionar proveedor.
* **Almacenamiento archive (días 181–365):**
  * **AWS S3 Glacier Deep Archive:** El costo por almacenamiento más bajo del mercado (~$0.00099 USD/GB-mes). *Desventaja:* Tiempos de recuperación de 12 a 48 horas y costos altos por solicitudes de API si un auditor exige logs de emergencia.
  * **GCP Cloud Storage Archive:** Costo ligeramente superior (~$0.0012 USD/GB-mes), pero ofrece **acceso en milisegundos** sin tiempos de descongelamiento, agilizando investigaciones forenses retrospectivas.

### 2.3. Red, Ingesta de SPECULATOR y VIGILES (NDR)
* **Costos de Egress (Salida de Datos):** Ambos proveedores penalizan la salida de datos hacia Internet (~$0.085–$0.09 USD/GB después del primer tier). Sin embargo, **AWS cobra tráfico entre Zonas de Disponibilidad (AZ)** ($0.01 USD/GB en cada sentido), lo cual puede encarecer la replicación de clústeres de OpenSearch y, si se selecciona en una evolución futura, Redpanda multi-AZ. GCP también cobra tráfico inter-zona, pero su red troncal privada global suele ofrecer menor latencia para ingesta de agentes distribuidos.
* **Captura de Tráfico de Red en la Nube (Cloud NDR):**
  * **AWS VPC Traffic Mirroring:** Cobra una tarifa fija por hora por cada interfaz de red (ENI) monitoreada (~$0.015 USD/hora por ENI). Si un cliente tiene 200 máquinas virtuales, el costo fijo escala rápidamente incluso si tienen poco tráfico.
  * **GCP Packet Mirroring:** Cobra principalmente por volumen de datos procesados (~$0.01–$0.02 USD/GB) más el balanceador interno, resultando más económico en entornos con muchos servidores de bajo tráfico.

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
| **Soberanía y Transferencia de Datos**<br>*(Arts. 36 y 37)* | Si los logs salen de México hacia EE. UU., se configura una **transferencia internacional**, obligando al cliente a declararlo en su Aviso de Privacidad y firmar cláusulas contractuales específicas. | **Región México (Central) en Querétaro (`mx-central-1`)**. Permite mantener el 100% de los logs dentro de territorio mexicano. | **Región Querétaro (`northamerica-south1`)**. También permite residencia de datos local en México. |
| **Uso de APIs de modelos**<br>*(Arts. 12 y 36)* | Antes de enviar datos a una API se deben verificar el endpoint y región de procesamiento, retención, uso para entrenamiento, subprocesadores, contrato y medidas de seguridad. La ubicación de la instancia de CASTRUM no garantiza la residencia de los datos enviados a la API. | Validar para cada modelo candidato la ruta de servicio, región disponible, condiciones contractuales y transferencia de datos. No asumir que una API usada desde AWS procesa los datos en `mx-central-1`. | Validar para cada modelo candidato la ruta de servicio, región disponible, condiciones contractuales y transferencia de datos. Gemini 4 es solo candidato de evaluación y no garantiza por sí mismo procesamiento en `northamerica-south1`. |
| **Medidas de Seguridad Técnicas**<br>*(Art. 19)* | Exige medidas administrativas, técnicas y físicas para evitar pérdida, alteración o acceso no autorizado, acordes al riesgo y desarrollo tecnológico. | Cumplimiento **ISO 27001, SOC 2 Type II**. Uso de **AWS KMS (CMEK)** para que el cliente o SPQR-INTELL controlen las llaves de cifrado. | Cumplimiento **ISO 27001, SOC 2 Type II**. Uso de **Cloud KMS (CMEK)** con cifrado en reposo por defecto en todos los discos y buckets. |
| **Deber de Confidencialidad y Disociación**<br>*(Arts. 3 Fracc. VIII y 21)* | Obligación de guardar secreto profesional incluso tras terminar el contrato y anonimizar datos cuando sea posible. | Aislamiento por VPC/Subredes, IAM granular y un pipeline de tratamiento de datos que deberá definirse y validarse antes de indexar. Vector es solo un candidato de evaluación futura; no se presupone que esté seleccionado ni que por sí mismo satisfaga este control. | Aislamiento por Proyectos/VPC Service Controls, IAM granular y un pipeline de tratamiento de datos que deberá definirse y validarse. Vector es solo un candidato de evaluación futura; no se presupone que esté seleccionado ni que por sí mismo satisfaga este control. |
| **Derechos ARCO, Bloqueo y Cancelación**<br>*(Arts. 3 Fracc. III, 11 y 25)* | Al terminar la relación con un cliente o ante solicitud de cancelación de un titular, los datos deben pasar a **bloqueo** (conservación sin uso activo por plazo legal) y luego suprimirse. | Políticas **ISM en OpenSearch** + **S3 Object Lock / Lifecycle Policies** para bloqueo inmutable y purga automatizada certificable. | Políticas **ISM en OpenSearch** + **Cloud Storage Bucket Lock / Retention Policies** para bloqueo y borrado automático. |
| **Notificación de Vulneraciones**<br>*(Art. 20)* | Si la infraestructura del SOC sufre una brecha que afecte datos personales, debe notificarse de inmediato al Responsable. | **AWS CloudTrail + GuardDuty** (monitoreo interno del plano de control) para auditoría forense inmediata. | **Cloud Audit Logs + Security Command Center** para trazabilidad completa de accesos administrativos. |

---

## 4. Estimación Comparativa de Costo Mensual (Escenario Piloto MSSP)

*Escenario base: 5 clientes piloto (~500 endpoints Windows administrados por SPECULATOR mediante Wazuh Agent), ingesta promedio de 50 GB/día y retención total de 365 días desde la ingesta: 90 días hot/online (~4.5 TB brutos), 90 días warm (~4.5 TB) y 185 días archive (~9.25 TB), para ~18.25 TB brutos en total. Estas cifras no incluyen compresión, réplicas ni sobrecarga de índices. El costo de la API de IA no está incluido y requiere estimar el uso por agente.*

El ciclo de 365 días es una base para comparar capacidad y costos, no una obligación legal general. Antes de aplicarlo a un tenant se debe definir su política conforme a la LFPDPPP y, cuando corresponda, GDPR u otras normas de privacidad aplicables, así como a la finalidad, el contrato y las retenciones legales documentadas.

| Componente de Infraestructura | Especificación Técnica | Costo Estimado AWS (`mx-central-1` / `us-east-1`*) | Costo Estimado GCP (`northamerica-south1`) |
| :--- | :--- | :--- | :--- |
| **Clúster SIEM & Analítica** *(PRAETORIUM)* | 2 nodos (16 vCPU, 64 GB RAM c/u) + 5 TB NVMe SSD (OpenSearch; ClickHouse como evolución futura) | ~$1,180 USD / mes | ~$1,090 USD / mes *(Custom VMs)* |
| **Core SOC & SOAR** *(Wazuh, TheHive y Shuffle)* | 1 nodo (8 vCPU, 32 GB RAM) + 500 GB SSD | ~$310 USD / mes | ~$285 USD / mes |
| **API de modelo** *(CONSILIUM)* | Consumo de tokens de entrada/salida, llamadas, modelo, endpoint, región y egreso; volumen pendiente de estimación | Por cotizar | Por cotizar |
| **Logs hot/online (días 1–90)** | ~4.5 TB de ingesta bruta; el volumen físico de OpenSearch debe dimensionarse aparte | Por recalcular | Por recalcular |
| **Logs warm (días 91–180)** | ~4.5 TB de ingesta bruta; servicio y clase cloud por evaluar | Por recalcular | Por recalcular |
| **Logs archive (días 181–365)** | ~9.25 TB de ingesta bruta; S3 Glacier Deep Archive vs. GCS Archive | Por recalcular | Por recalcular |
| **Red y Transferencia (Egress)** | 1.5 TB/mes de tráfico saliente (dashboards, reportes, APIs) | ~$135 USD / mes | ~$130 USD / mes |
| **TOTAL MENSUAL ESTIMADO** | Recalcular con tarifas vigentes; las estimaciones previas incluían inferencia local y no incluyen consumo de API | Pendiente | Pendiente |

*\*Nota: Las cantidades son estimaciones de datos brutos a 50 GB/día, no un dimensionamiento de discos o índices. La disponibilidad regional de servicios cloud y del endpoint de modelo seleccionado debe validarse antes del aprovisionamiento y de enviar datos.*

Vector y Redpanda no forman parte del stack aprobado ni del MVP. La estimación no desglosa costos para evaluarlos; si se consideran posteriormente, deberán recalcularse cómputo, almacenamiento, red y operación del escenario.

---

## 5. Veredicto y Recomendación Estratégica

1. **Recomendación Financiera y Operativa (Corto/Mediano Plazo): GCP**
   * **Por qué:** Los *Custom Machine Types* permiten ajustar la RAM de OpenSearch y ClickHouse al milímetro sin pagar por capacidad ociosa, sus costos de red inter-zona y almacenamiento de archivo con lectura instantánea son más predecibles, y ofrece región nativa en Querétaro (`northamerica-south1`).
2. **Recomendación por Ecosistema y Disponibilidad de Hardware (Escala Enterprise): AWS**
   * **Por qué:** Si prevén escalar agresivamente el uso de instancias con GPU bajo demanda o aprovechar procesadores ARM **Graviton** para reducir el costo por GB indexado en ClickHouse, AWS ofrece mayor profundidad de catálogo y mayor facilidad para contratar ingenieros *DevSecOps* certificados en México.
3. **Estrategia de Portabilidad Cloud:**
   * Utilizar **Terraform**, aprobado como herramienta de infraestructura como código, para hacer reproducible la definición de infraestructura. El despliegue inicial de contenedores se mantiene en **Docker Compose**; K3s no forma parte del MVP, de acuerdo con ADR-003.
   * La portabilidad entre AWS y GCP es una meta de diseño, no una garantía de migración automática ni un compromiso de tiempo. No se promete una migración en menos de 48 horas. Cualquier objetivo de tiempo deberá fijarse después de definir el alcance —servicios, datos, interrupción tolerable y RPO— y validarse mediante un ejercicio representativo que incluya recursos específicos del proveedor, identidad, redes, estado de Terraform, transferencia de datos, costos, corte y recuperación. La selección de AWS o GCP sigue pendiente.
   * Vector y Redpanda se mantienen como candidatos de evaluación futura, no como dependencias del escenario base. Evaluar Vector si se requiere unificar el procesamiento de telemetría o enrutarla a varios destinos. Evaluar Redpanda solo si las mediciones justifican buffering durable, replay o consumidores independientes; el promedio estimado de 50 GB diarios no basta por sí solo. Antes de incorporarlos, validar integración con Wazuh/OpenSearch, picos, pérdida tolerable, latencia, recursos, respaldos, alta disponibilidad y costo.