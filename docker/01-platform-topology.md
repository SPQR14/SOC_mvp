# CASTRUM: Topología de Plataforma

## 1. Objetivo

Describir cómo se organiza físicamente CASTRUM y cómo aloja las capacidades de SPQR-INTELL. Este documento define la topología conceptual de despliegue y las relaciones entre cómputo, redes, servicios y almacenamiento persistente.

La topología es una especificación de diseño. No representa una instalación existente ni selecciona un proveedor cloud.

## 2. Alcance

### Incluye

- Los perfiles de capacidad de cómputo de CASTRUM.
- La ubicación conceptual de los componentes aprobados.
- Los flujos de telemetría y operación entre las capas SPQR-INTELL.
- La segmentación lógica de redes de contenedores.
- Los criterios de persistencia, certificados, secretos, DNS, observabilidad, respaldos y recuperación.

### No incluye

- Artefactos ejecutables de despliegue ni automatización.
- Parámetros concretos de servicios, sistemas operativos o redes.
- La selección de proveedor, región o servicio cloud.
- La definición de alta disponibilidad, clústeres o distribución final de componentes entre hosts.
- La implementación de componentes que estén en evaluación o roadmap.

## 3. Requisitos de Infraestructura

Los perfiles siguientes son referencias de capacidad. Deben validarse con mediciones de ingesta, retención, consultas, sensores y carga de modelos antes de establecer el tamaño de producción.

| Perfil | CPU | RAM | Disco | Red |
|---|---:|---:|---:|---:|
| Mínimo: pruebas de concepto | 8 vCPU | 32 GB | 1 TB SSD | 1 Gbps |
| Recomendado: operación continua | 16 vCPU | 64 GB | 2 TB NVMe | 1 Gbps |
| MSSP inicial: hasta 10 clientes pequeños | 32 vCPU | 128 GB | 4 TB NVMe | 10 Gbps recomendado |

El sistema operativo base aprobado para CASTRUM es Ubuntu Server LTS. Los datos y respaldos deberán contar con capacidad independiente del espacio temporal de contenedores. El dimensionamiento final dependerá del volumen de eventos, la retención acordada y el número de clientes.

Los perfiles no implican que todos los componentes deban residir en un único host. La fundación admite una o varias instancias de cómputo; la distribución se definirá después de validar dependencias, rendimiento, disponibilidad y costo.

## 4. Topología Física

CASTRUM comprende el plano de cómputo que ejecuta los servicios contenedorizados, sus redes lógicas y sus volúmenes persistentes. Conceptualmente se distinguen:

- **Host o conjunto principal de cómputo:** ejecuta los componentes de la plataforma. El número de hosts no está fijado por las decisiones actuales.
- **Punto de entrada:** Traefik recibe las conexiones publicadas y las dirige a los servicios internos autorizados.
- **Servicios de seguridad y datos:** PRAETORIUM recibe telemetría de SPECULATOR y VIGILES; CENTURIO mantiene la lógica de detección que consume la telemetría.
- **Servicios de operación:** TRIBUNUS y LEGATUS gestionan casos, análisis y automatización.
- **Servicios de inteligencia:** CONSILIUM ejecuta LangGraph y skills por agente dentro de CASTRUM y consume un modelo fundacional mediante una API externa. El modelo no accede directamente a cuentas cloud de clientes; las consultas pasan por un conector por tenant con permisos mínimos. El proveedor, modelo, endpoint, región y condiciones de datos siguen pendientes. No se dimensiona CASTRUM para inferencia local con GPU.
- **Servicios de soporte de CASTRUM:** Step-CA emite certificados para identidades internas; Docker Secrets entrega secretos a los servicios que los requieren.
- **Almacenamiento persistente:** conserva índices, casos, configuración, material criptográfico y respaldos según su criticidad.
- **Fuentes externas de telemetría:** los endpoints administrados por Wazuh Agent reportan a PRAETORIUM. Los sensores Suricata y Zeek requieren una fuente de tráfico visible; el mecanismo de captura o mirroring depende del entorno y sigue sujeto a validación.

```mermaid
flowchart TB
    Operators["Analistas"]
    Admins["Administradores autorizados"]
    Endpoints["Endpoints con SPECULATOR<br/>Wazuh Agent"]
    Traffic["Tráfico de red visible para los sensores"]
    Persistent["Almacenamiento persistente<br/>y destino de respaldo separados"]
    CustomerCloud["Cuenta/proyecto cloud del cliente<br/>AWS o GCP"]
    TenantConnector["Conector por tenant<br/>permisos mínimos; ubicación por definir"]

    subgraph CASTRUM["CASTRUM: plano principal de cómputo"]
        Proxy["Traefik"]
        CA["Step-CA"]
        Secrets["Docker Secrets"]
        Management["Acceso administrativo restringido"]

        subgraph SecurityServices["Servicios de seguridad"]
            Sensors["VIGILES<br/>Suricata y Zeek"]
            Data["PRAETORIUM<br/>Wazuh, OpenSearch,<br/>OpenSearch Dashboards"]
            Detection["CENTURIO<br/>Sigma, ATT&CK y reglas"]
            Cases["TRIBUNUS<br/>TheHive y Cortex"]
            Automation["LEGATUS<br/>Shuffle"]
            AI["CONSILIUM<br/>LangGraph, skills por agente,<br/>RAG"]
        end

    end

    ModelAPI["API de modelo fundacional<br/>Proveedor y modelo pendientes"]
    CustomerCloud <-->|consultas autorizadas| TenantConnector
    TenantConnector <-->|contexto mínimo autorizado| AI
    Operators --> Proxy
    Admins --> Management
    Proxy --> Data
    Proxy --> Cases
    Proxy --> Automation
    Endpoints --> Data
    Traffic --> Sensors
    Sensors --> Data
    Data --> Detection
    Detection --> Cases
    Cases <--> Automation
    Data <--> AI
    Cases <--> AI
    Automation <--> AI
    AI -->|contexto mínimo autorizado| ModelAPI
    ModelAPI -->|respuestas| AI
    CA --> Proxy
    CA --> Data
    CA --> Cases
    CA --> Automation
    Secrets --> Data
    Secrets --> Cases
    Secrets --> Automation
    Secrets --> AI
    Data --> Persistent
    Cases --> Persistent
    CA --> Persistent
```

El diagrama es lógico: no establece que cada capacidad corresponda a un contenedor, que todos los servicios compartan host ni que el tráfico de red llegue a VIGILES mediante un mecanismo ya seleccionado. El conector por tenant y su ubicación son conceptuales; su identidad, despliegue y alcance requieren diseño por proveedor. El modelo no se conecta directamente a la nube del cliente ni recibe credenciales. La API se representa fuera de CASTRUM; su proveedor y endpoint están pendientes. No se deben enviar datos de clientes hasta aprobar los controles de privacidad y tratamiento correspondientes. ClickHouse no aparece como servicio desplegado porque está en evaluación avanzada y fuera del MVP inicial.

## 5. Topología Lógica

SPECULATOR y VIGILES son fuentes independientes de telemetría que convergen en PRAETORIUM. No existe una dependencia arquitectónica en la que VIGILES reciba o procese la telemetría de SPECULATOR.

Desde PRAETORIUM, las detecciones de CENTURIO alimentan la investigación y gestión de casos en TRIBUNUS. LEGATUS coordina workflows de respuesta sujetos a aprobación humana cuando la acción sea crítica. CONSILIUM asiste el análisis consultando el contexto autorizado de PRAETORIUM, TRIBUNUS y LEGATUS; SCRIBA produce los reportes. IMPERIUM gobierna las capacidades y sus controles de acceso, auditoría y separación por tenant.

```mermaid
flowchart LR
    Spec["SPECULATOR<br/>Wazuh Agent"]
    Vig["VIGILES<br/>Suricata y Zeek"]
    Prae["PRAETORIUM<br/>Wazuh y OpenSearch"]
    Cent["CENTURIO<br/>Sigma, ATT&CK y reglas"]
    Trib["TRIBUNUS<br/>TheHive y Cortex"]
    Leg["LEGATUS<br/>Shuffle"]
    Cons["CONSILIUM<br/>LangGraph y skills por agente"]
    ModelAPI["API de modelo fundacional<br/>Pendiente de selección"]
    Scriba["SCRIBA<br/>Reporting"]
    Imperium["IMPERIUM<br/>Gobierno y controles MSSP"]

    Spec --> Prae
    Vig --> Prae
    Prae --> Cent
    Cent --> Trib
    Trib <--> Leg
    Prae <--> Cons
    Trib <--> Cons
    Leg <--> Cons
    Cons <--> ModelAPI
    Cons --> Scriba
    Imperium -.-> Spec
    Imperium -.-> Vig
    Imperium -.-> Prae
    Imperium -.-> Cent
    Imperium -.-> Trib
    Imperium -.-> Leg
    Imperium -.-> Cons
```

La recuperación de conocimiento con RAG es un requisito arquitectónico de CONSILIUM. La base vectorial, el modelo de embeddings y la estrategia de persistencia siguen pendientes de decisión; esta topología no asigna esos elementos a un servicio concreto.

## 6. Estrategia de Redes

Las redes separan responsabilidades y limitan la comunicación a los flujos requeridos. Se conservan los nombres conceptuales establecidos en los fundamentos de CASTRUM:

| Red lógica | Propósito | Responsabilidades y límites |
|---|---|---|
| `soc-external` | Entrada de usuarios y conexiones publicadas. | Conecta Traefik con los servicios que deban exponerse. Los servicios de datos no se publican directamente. |
| `soc-management` | Administración de la plataforma. | Restringida a operadores autorizados y a las funciones de gestión del host y los servicios. No es una red de acceso para clientes. |
| `soc-apps` | Comunicación entre servicios de aplicación. | Permite las integraciones necesarias entre PRAETORIUM, TRIBUNUS, LEGATUS y CONSILIUM. |
| `soc-data` | Acceso a datos y almacenamiento. | Limita el acceso a OpenSearch y a los componentes que requieran persistencia o consultas de datos. |

La separación lógica no sustituye controles de identidad, autenticación ni autorización. Las reglas de exposición y los flujos permitidos deberán definirse durante el diseño detallado. Los nombres `soc-public` y `soc-ai` no se adoptan aquí porque los documentos base ya definen `soc-external` y `soc-apps`; CONSILIUM utiliza las redes existentes según sus dependencias.

## 7. Estrategia de Nombres

Los nombres deben ser consistentes, descriptivos y estables, y reflejar la capa y función sin codificar datos sensibles.

- **Contenedores y servicios:** identificar la capacidad SPQR-INTELL y el componente técnico, por ejemplo, PRAETORIUM junto con OpenSearch. No usar el nombre de una herramienta como sustituto de la capa.
- **Volúmenes:** distinguir capa, componente y tipo de dato persistido; separar datos operativos de configuración y respaldos.
- **Redes:** utilizar los nombres conceptuales establecidos para CASTRUM: `soc-external`, `soc-management`, `soc-apps` y `soc-data`.
- **Certificados:** identificar servicio y propósito con una identidad interna estable. No incluir secretos ni datos de clientes en nombres o atributos innecesarios.
- **DNS interno:** usar nombres de servicio estables y un espacio de nombres privado definido por la organización. No registrar nombres internos en DNS público ni asumir un dominio público específico.
- **Multi-tenancy:** mantener los nombres de las capas globales. La separación por tenant se aplica a identidades, permisos, datos y procesos; no se crean capas con sufijos de cliente.

La convención exacta de nombres de recursos se concretará en el diseño de despliegue, manteniendo estas reglas.

## 8. Persistencia

La persistencia debe sobrevivir a la sustitución o recreación de un contenedor. Los volúmenes críticos requieren respaldo y restauración probados.

### Crítico

La pérdida de estos datos afecta directamente la operación o la capacidad de recuperación:

- **PRAETORIUM:** índices, alertas y datos de seguridad retenidos en OpenSearch; datos y estado operativo de Wazuh que no puedan reconstruirse sin pérdida.
- **TRIBUNUS:** casos, evidencias, comentarios y metadatos de TheHive.
- **CASTRUM / Step-CA:** base de datos de la autoridad certificadora y material criptográfico privado, protegidos con acceso restringido.
- **Configuración operativa:** ajustes de servicios y reglas necesarios para reconstruir el comportamiento aprobado de la plataforma.

### Importante

Su pérdida es recuperable, pero requiere esfuerzo o retrasa la operación:

- Reglas y detecciones de CENTURIO, mapas ATT&CK y workflows de LEGATUS versionados en el repositorio correspondiente.
- Modelos aprobados de CONSILIUM y datos necesarios para su operación, considerando el costo y el tiempo de volver a obtenerlos.
- Configuración de Traefik, identidades de servicio internas, certificados emitidos y registros operativos necesarios para auditar el servicio.
- Datos de observabilidad y registros de auditoría dentro de su periodo de retención.

### Temporal

Puede regenerarse o descartarse conforme a las políticas operativas:

- Archivos temporales, cachés y resultados intermedios de análisis.
- Datos transitorios de procesamiento y colas que no constituyan la única copia de un evento.
- Logs de ejecución de contenedores fuera del periodo de retención definido.

Los datos temporales no deben utilizarse como única ubicación de evidencias, casos, secretos ni índices que deban conservarse.

## 9. Reverse Proxy

Traefik es el punto de entrada para los servicios publicados de SPQR-INTELL. Sus responsabilidades conceptuales son:

- Recibir conexiones externas autorizadas y dirigirlas al servicio correspondiente.
- Terminar TLS para las rutas que se publiquen.
- Evitar que OpenSearch, Wazuh Manager, bases de datos y servicios internos queden expuestos directamente.
- Mantener una separación clara entre acceso de usuario y administración de la plataforma.

La exposición de cada servicio deberá aprobarse según su función y su audiencia. No se definen aquí rutas, puertos ni reglas concretas.

## 10. PKI y TLS

Step-CA proporciona la autoridad certificadora interna de CASTRUM. TLS protege las comunicaciones entre usuarios, el punto de entrada y los servicios internos que lo requieran.

- **Emisión:** los servicios presentan una identidad y reciben certificados internos conforme a la política de CASTRUM.
- **Consumo:** Traefik y los servicios autorizados utilizan certificados para validar su identidad y proteger sus comunicaciones. La emisión para Wazuh Agent o los sensores no se presume en esta topología; dependerá de la integración aprobada para cada componente.
- **Renovación:** los certificados deben renovarse antes de vencer y los servicios afectados deben poder adoptar el certificado renovado sin dejar conexiones desprotegidas.

La clave privada de la autoridad certificadora es un activo crítico: su acceso se restringe y su respaldo debe protegerse de manera independiente. Los nombres DNS internos de los certificados deben coincidir con las identidades de servicio aprobadas.

## 11. Gestión de Secretos

Docker Secrets es el mecanismo aprobado para entregar secretos a los servicios de CASTRUM sin incorporarlos al repositorio ni dejarlos en imágenes de contenedor.

- Las credenciales, tokens, claves privadas y claves de API deben limitarse al servicio que las necesita.
- Los secretos deben contar con un responsable, un ciclo de rotación y un tratamiento definido para respaldo y recuperación.
- No se deben incluir secretos en logs, nombres de recursos, documentación pública ni imágenes.
- HashiCorp Vault permanece como evolución futura para necesidades avanzadas de gestión y rotación; no forma parte del despliegue actual.

## 12. DNS Interno

Los servicios deben tener identidades internas estables para que sus integraciones no dependan de direcciones efímeras de contenedor.

- La resolución de nombres internos pertenece a un espacio privado controlado por la organización.
- Los servicios publicados utilizan nombres resueltos mediante la infraestructura DNS autorizada y acceden por Traefik.
- Las comunicaciones internas utilizan identidades de servicio coherentes con sus certificados.
- No se especifica ni se inventa un dominio público; el espacio de nombres y sus registros se definirán en el diseño detallado.
- Los nombres y registros no deben revelar secretos ni permitir eludir controles de acceso.

## 13. Observabilidad de Plataforma

La observabilidad permite detectar degradación de CASTRUM y confirmar la continuidad de las capacidades de SPQR-INTELL, sin introducir una plataforma de monitoreo adicional.

### Medir

- Uso y tendencias de CPU, memoria, almacenamiento y red.
- Capacidad libre, crecimiento de índices y consumo de persistencia.
- Tasas de ingesta, eventos y alertas; retrasos de indexación y latencia de consultas.
- Disponibilidad y tiempos de respuesta de los servicios esenciales.
- Ejecución y resultado de respaldos, y resultados de pruebas de restauración.

### Monitorear

- Estado de Ubuntu Server y de los servicios contenedorizados.
- Estado de Wazuh, OpenSearch, OpenSearch Dashboards, TheHive, Cortex, Shuffle y CONSILIUM.
- Continuidad de telemetría de SPECULATOR y visibilidad de tráfico para VIGILES.
- Expiración de certificados y fallas de emisión o renovación.
- Errores de integración, autenticación, almacenamiento y saturación de recursos.

### Registrar

- Logs de servicios y del sistema, eventos de auditoría y cambios administrativos.
- Inicio, resultado y error de workflows de LEGATUS, con usuario, evidencias y tenant cuando aplique.
- Consultas críticas, accesos a datos y exportaciones que deban auditarse.
- Eventos de emisión y renovación de certificados, y operaciones de respaldo y recuperación.

Los registros deben protegerse contra acceso no autorizado y conservarse según la retención aplicable.

## 14. Estrategia de Backups

Los respaldos deben mantenerse separados del host y del volumen primario, protegidos contra acceso no autorizado y sujetos a pruebas periódicas.

| Datos a respaldar | Frecuencia conceptual | Criticidad |
|---|---|---|
| Configuración de servicios, redes, reglas, automatizaciones y parámetros operativos necesarios para reconstruir CASTRUM. | Diaria y después de cambios relevantes. | Crítica |
| Datos persistentes de PRAETORIUM, incluidos snapshots de OpenSearch y los datos operativos de Wazuh requeridos. | Respaldo completo semanal y un punto de recuperación recuperable al menos cada 24 horas. Usar copias incrementales solo si el mecanismo disponible las soporta y se valida su restauración; de lo contrario, realizar copias completas diarias. | Crítica |
| Casos y evidencias de TRIBUNUS. | Respaldo completo semanal y un punto de recuperación recuperable al menos cada 24 horas. Usar copias incrementales solo si el mecanismo disponible las soporta y se valida su restauración; de lo contrario, realizar copias completas diarias. | Crítica |
| Base de datos y material de recuperación de Step-CA. | Diaria y después de cambios relevantes, con un punto de recuperación no mayor a 24 horas. | Crítica |
| Configuraciones y documentación operativa versionadas. | Continuamente mediante control de versiones; copia de respaldo periódica. | Importante |
| Datos temporales, cachés y logs regenerables. | Según necesidad y política de retención; no son prioridad de recuperación. | Temporal |

Los objetivos de referencia definidos para CASTRUM son **RPO máximo de 24 horas** y **RTO de 4 horas**. Para cumplirlos, los datos críticos deben contar con un punto de recuperación recuperable al menos cada 24 horas. El respaldo completo semanal se conserva como copia de referencia y se complementa con copias incrementales diarias únicamente cuando el mecanismo disponible las soporte y su restauración se haya validado; de lo contrario, se requieren copias completas diarias. Las pruebas de restauración deben realizarse al menos mensualmente y verificar ambos objetivos.

## 15. Disaster Recovery

La recuperación se basa en recrear servicios y restablecer sus datos persistentes desde copias protegidas. Los objetivos de referencia son RPO máximo de 24 horas y RTO de 4 horas; no se consideran garantizados hasta validarlos mediante ejercicios.

### Pérdida de contenedor

Recrear el servicio desde la versión y configuración aprobadas, volver a asociarlo con sus redes y volúmenes persistentes y comprobar sus integraciones. Los datos persistentes no deben depender del ciclo de vida del contenedor.

### Pérdida de volumen

Restaurar el conjunto afectado desde su respaldo más reciente. Validar integridad y permisos, iniciar el servicio dependiente y comprobar la disponibilidad de los datos antes de reanudar la operación normal.

### Pérdida de host

Provisionar capacidad de cómputo sustituta con el sistema operativo base aprobado, restablecer la configuración de CASTRUM y recuperar los volúmenes y datos según su criticidad. Restaurar primero la autoridad de certificados y los servicios de datos requeridos para habilitar, de forma controlada, las integraciones de seguridad y operación.

La recuperación debe verificar acceso, segmentación, certificados, integridad de datos e ingesta antes de declarar los servicios disponibles.

## 16. Riesgos

- **Dimensionamiento o presupuesto insuficientes:** OpenSearch, retención histórica, telemetría de red y consumo de la API de CONSILIUM pueden exceder las estimaciones. Mitigación: pruebas de carga, medición de tokens y costos por caso, y seguimiento de capacidad y egreso.
- **Exposición de datos mediante la API de modelo:** las solicitudes pueden procesarse fuera del entorno operado por SPQR-INTELL. Mitigación: aprobar clasificación y minimización de datos, residencia, retención, uso para entrenamiento, subprocesadores y controles multi-tenant antes de producción.
- **Punto único de falla:** el diseño vigente no establece alta disponibilidad ni distribución de servicios entre varios hosts. Mitigación: documentar el impacto y decidir resiliencia con base en los requisitos del servicio.
- **Visibilidad de VIGILES:** Suricata y Zeek solo detectan tráfico que puedan observar; el mecanismo de captura depende del entorno. Mitigación: validar fuentes y cobertura antes de aceptar la capacidad de red.
- **Pérdida o corrupción de datos:** índices, casos y evidencias son críticos. Mitigación: respaldos separados, retención definida y pruebas de restauración.
- **Exposición de servicios internos:** una segmentación deficiente puede exponer datos o interfaces administrativas. Mitigación: publicar solo servicios aprobados mediante Traefik y restringir la administración.
- **Compromiso de secretos o PKI:** la exposición de credenciales o de la clave de Step-CA puede afectar toda la plataforma. Mitigación: mínimo privilegio, protección de respaldos y rotación controlada.
- **Aislamiento multi-tenant insuficiente:** un error de acceso o filtrado puede exponer datos entre clientes. Mitigación: validar la separación en identidad, datos, casos, automatizaciones y consultas.
- **RAG todavía sin implementación tecnológica seleccionada:** la base vectorial y los embeddings siguen pendientes. Mitigación: no asumir su presencia en CASTRUM hasta cerrar las decisiones correspondientes.

## 17. Criterios de Aceptación

CASTRUM podrá considerarse especificado para pasar al diseño detallado cuando:

- [ ] Se documenten los perfiles mínimo, recomendado y MSSP con capacidad de CPU, RAM, disco y red.
- [ ] Se defina la ubicación conceptual de cada capa y se mantenga explícita la distinción entre topología lógica y distribución de hosts.
- [ ] SPECULATOR y VIGILES aparezcan como fuentes independientes que convergen en PRAETORIUM.
- [ ] Se identifiquen los servicios expuestos y se establezca Traefik como punto de entrada aprobado.
- [ ] Se documenten las redes `soc-external`, `soc-management`, `soc-apps` y `soc-data`, con sus responsabilidades.
- [ ] Se clasifiquen datos críticos, importantes y temporales, y se identifiquen los componentes que los generan.
- [ ] Se establezcan criterios para Step-CA, consumo de certificados y renovación.
- [ ] Se documente Docker Secrets como mecanismo actual y Vault como evolución futura.
- [ ] Se defina un espacio privado de DNS sin inventar un dominio público.
- [ ] Se identifiquen las métricas, eventos y registros necesarios para observar CASTRUM.
- [ ] Se definan respaldos completos semanales y puntos de recuperación diarios para los datos críticos, con un intervalo máximo de 24 horas.
- [ ] Se documenten los escenarios de recuperación para contenedor, volumen y host.
- [ ] Se validen mediante pruebas mensuales un RPO máximo de 24 horas y un RTO de 4 horas.
- [ ] Se revisen riesgos de capacidad, visibilidad de red, persistencia, exposición, secretos y aislamiento MSSP.
- [ ] Se mantenga ClickHouse fuera del MVP inicial y no se asuma una implementación de RAG cuya tecnología sigue pendiente.