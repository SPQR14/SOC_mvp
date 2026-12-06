# CASTRUM: Topología de Plataforma

## 1. Objetivo

Describir cómo se organiza físicamente CASTRUM y cómo aloja los componentes de SPQR-INTELL. Este documento establece una especificación conceptual de despliegue para orientar el diseño posterior, sin definir configuraciones ejecutables.

La topología busca separar el acceso externo, la administración, las aplicaciones y los datos; limitar la exposición de servicios; y permitir la recuperación de la plataforma.

## 2. Alcance

### Incluye

- Los perfiles de capacidad de referencia para CASTRUM.
- La relación entre los hosts de plataforma y las capacidades SPQR-INTELL.
- La segmentación conceptual de redes.
- Las convenciones de nombres, persistencia, certificados y DNS interno.
- Los principios de observabilidad, respaldo y recuperación.

### No incluye

- Artefactos ejecutables ni parámetros concretos de implementación.
- La selección de un proveedor cloud o de servicios gestionados.
- La topología específica de captura de tráfico para VIGILES.
- La implementación futura de ClickHouse, Vault u otras tecnologías en evaluación.

Las capacidades mencionadas como actuales corresponden a la línea base documental. Su inclusión no implica que ya estén desplegadas o validadas en producción.

## 3. Requisitos de Infraestructura

Los siguientes perfiles provienen de los fundamentos de CASTRUM y son referencias de capacidad, no tamaños de una instancia específica. Deben validarse con pruebas de carga, costos y disponibilidad antes del despliegue.

| Perfil | CPU | RAM | Disco | Redes |
|---|---:|---:|---|---|
| Mínimo | 8 vCPU | 32 GB | 1 TB SSD | 1 Gbps |
| Recomendado | 16 vCPU | 64 GB | 2 TB NVMe | 1 Gbps |
| MSSP inicial | 32 vCPU | 128 GB | 4 TB NVMe | 10 Gbps recomendado |

El perfil mínimo está orientado a pruebas de concepto en la nube; el recomendado, a operación continua; y el perfil MSSP inicial, a una operación de hasta diez clientes pequeños. El crecimiento de PRAETORIUM, en particular su consumo de memoria y almacenamiento, debe validarse con volúmenes de telemetría representativos.

Para los perfiles recomendado y MSSP se contempla almacenamiento de respaldo independiente del almacenamiento operativo. La cantidad de hosts y la distribución de servicios no quedan fijadas por estos perfiles: CASTRUM puede utilizar una o varias unidades de cómputo según los resultados de validación.

## 4. Topología Física

### Host principal

El host principal es la unidad de cómputo de CASTRUM basada en Ubuntu Server LTS. Aloja el motor Docker y los servicios de la plataforma que se asignen a esa unidad. La plataforma puede comenzar concentrada en una unidad de cómputo o distribuirse en varias; el número definitivo no está establecido.

La distribución física debe respetar la función y el perfil de carga de cada componente:

- **CASTRUM:** sistema operativo, Docker, Traefik y Step-CA.
- **PRAETORIUM:** Wazuh, OpenSearch y OpenSearch Dashboards. OpenSearch requiere especial atención a memoria, disco y retención.
- **VIGILES:** Suricata y Zeek se ubican donde puedan observar el tráfico requerido. Su ubicación y el método de captura se determinarán según el entorno y los requisitos de visibilidad.
- **TRIBUNUS:** TheHive y Cortex.
- **LEGATUS:** Shuffle.
- **CONSILIUM:** Ollama, los modelos Qwen y Llama, y LangGraph.
- **CENTURIO:** reglas Sigma, mapeos ATT&CK y reglas de detección asociadas a las plataformas.
- **SPECULATOR:** Wazuh Agent se instala en los endpoints monitoreados; no es un servicio que resida en el host principal de CASTRUM.
- **IMPERIUM:** controles de gobierno, RBAC, auditoría y segregación multi-tenant aplican transversalmente; no se representa como un contenedor o producto independiente.

ClickHouse está considerado para una evolución futura de PRAETORIUM y no forma parte de esta topología inicial.

### Interacciones físicas y de servicio

- Los endpoints envían telemetría de SPECULATOR a Wazuh en PRAETORIUM.
- Los sensores VIGILES envían sus eventos a PRAETORIUM. La arquitectura no asume una ubicación de sensor ni un método de mirroring específico.
- Los usuarios acceden a las interfaces publicadas mediante Traefik; las interfaces de administración y datos no deben exponerse directamente.
- PRAETORIUM proporciona eventos y alertas a CENTURIO, TRIBUNUS y CONSILIUM según sus funciones.
- LEGATUS orquesta integraciones con PRAETORIUM, TRIBUNUS y CONSILIUM, sujetándose a los controles de aprobación aplicables.
- Step-CA emite certificados para los servicios internos que requieran TLS.
- IMPERIUM establece controles transversales de acceso, auditoría y separación por cliente.

```mermaid
flowchart TB
    subgraph Endpoints["Endpoints monitoreados"]
        Endpoint["Activos Windows y Linux"]
        Speculator["SPECULATOR<br/>Wazuh Agent"]
        Endpoint --> Speculator
    end

    subgraph VigilesPlacement["Punto de observación de red<br/>ubicación por definir"]
        Traffic["Tráfico visible"]
        Suricata["VIGILES<br/>Suricata"]
        Zeek["VIGILES<br/>Zeek"]
        Traffic --> Suricata
        Traffic --> Zeek
    end

    subgraph Castrum["CASTRUM<br/>Ubuntu Server LTS y Docker"]
        Proxy["Traefik"]
        CA["Step-CA"]

        subgraph SecurityPlatform["Servicios de SPQR-INTELL"]
            Wazuh["PRAETORIUM<br/>Wazuh"]
            OpenSearch["PRAETORIUM<br/>OpenSearch"]
            Dashboards["PRAETORIUM<br/>OpenSearch Dashboards"]
            Centurio["CENTURIO<br/>Sigma, ATT&CK y reglas"]
            Tribunus["TRIBUNUS<br/>TheHive y Cortex"]
            Legatus["LEGATUS<br/>Shuffle"]
            Consilium["CONSILIUM<br/>Ollama, modelos y LangGraph"]
        end
    end

    Users["Usuarios y administración"]
    Imperium["IMPERIUM<br/>Gobierno transversal"]
    Reports["Reporting<br/>SCRIBA"]

    Speculator --> Wazuh
    Wazuh --> OpenSearch
    Suricata --> OpenSearch
    Zeek --> OpenSearch
    OpenSearch --> Dashboards
    OpenSearch --> Centurio
    Centurio --> Tribunus
    Tribunus <--> Legatus
    OpenSearch --> Consilium
    Tribunus --> Consilium
    Legatus --> Consilium
    Consilium --> Reports
    Users --> Proxy
    Proxy --> Dashboards
    Proxy --> Tribunus
    Proxy --> Legatus
    CA -. "certificados TLS" .-> Proxy
    CA -. "certificados TLS" .-> SecurityPlatform
    Imperium -. "controles" .-> SecurityPlatform
    Imperium -. "controles" .-> Endpoints
```

El diagrama es una vista de responsabilidades e interacciones; no fija la cantidad de hosts, la ubicación de VIGILES ni una implementación de red específica.

## 5. Topología Lógica

El flujo de telemetría comienza en SPECULATOR y VIGILES como fuentes independientes que convergen en PRAETORIUM. A partir de ahí, la información alimenta detección, investigación, respuesta y asistencia de IA. Reporting es una salida de CONSILIUM mediante SCRIBA, no una capa de infraestructura separada.

La secuencia solicitada SPECULATOR → VIGILES → PRAETORIUM no representa una dependencia directa entre SPECULATOR y VIGILES. Para mantener la arquitectura acordada, el diagrama muestra ambas capacidades en paralelo y conserva la secuencia operativa desde PRAETORIUM.

```mermaid
flowchart LR
    Speculator["SPECULATOR<br/>Wazuh Agent"]
    Vigiles["VIGILES<br/>Suricata y Zeek"]
    Praetorium["PRAETORIUM<br/>Wazuh, OpenSearch y Dashboards"]
    Centurio["CENTURIO<br/>Sigma, ATT&CK y reglas"]
    Tribunus["TRIBUNUS<br/>TheHive y Cortex"]
    Legatus["LEGATUS<br/>Shuffle"]
    Consilium["CONSILIUM<br/>Ollama, Qwen, Llama y LangGraph"]
    Scriba["Reporting<br/>SCRIBA"]
    Imperium["IMPERIUM<br/>Gobierno transversal"]

    Speculator --> Praetorium
    Vigiles --> Praetorium
    Praetorium --> Centurio
    Centurio --> Tribunus
    Tribunus --> Legatus
    Praetorium --> Consilium
    Tribunus --> Consilium
    Legatus --> Consilium
    Consilium --> Scriba
    Imperium -. "gobierna y controla" .-> Praetorium
    Imperium -.-> Centurio
    Imperium -.-> Tribunus
    Imperium -.-> Legatus
    Imperium -.-> Consilium
```

Las conexiones del diagrama expresan flujos funcionales. No establecen protocolos, interfaces ni automatizaciones específicas.

## 6. Estrategia de Redes

CASTRUM conserva los dominios lógicos ya definidos para la plataforma. Los nombres indican responsabilidades y no configuran por sí mismos aislamiento, reglas de acceso ni exposición.

| Red lógica | Propósito | Responsabilidades |
|---|---|---|
| `soc-external` | Borde de acceso de usuarios y servicios autorizados. | Conducir el acceso publicado a través de Traefik. No implica que los servicios internos tengan exposición directa. |
| `soc-management` | Administración de la plataforma. | Restringir el acceso de operadores a la gestión de hosts y servicios. |
| `soc-apps` | Comunicación entre aplicaciones. | Conectar los servicios de PRAETORIUM, TRIBUNUS, LEGATUS y CONSILIUM únicamente para sus integraciones previstas. |
| `soc-data` | Acceso a almacenamiento y servicios de datos. | Limitar el acceso a OpenSearch y otros componentes de persistencia a los servicios que lo requieran. |

`soc-external` mantiene el nombre usado en los fundamentos de CASTRUM; cumple la función de borde que podría describirse como una red pública, pero no declara una red adicional `soc-public`. Tampoco se define `soc-ai` como red independiente en esta línea base: CONSILIUM se integra mediante los dominios de aplicación y datos existentes, con acceso limitado a sus necesidades. Cualquier segmentación adicional debe aprobarse y documentarse antes de considerarse parte de la topología.

Las redes deben limitar las rutas entre dominios y evitar que el acceso a una interfaz de usuario implique acceso a los datos subyacentes. La segmentación cloud y Docker se diseñará de forma coherente, sin asumir que una red lógica sustituye controles de identidad o autorización.

## 7. Estrategia de Nombres

Los nombres deben ser consistentes, legibles, estables y basados en la nomenclatura oficial. Se usarán minúsculas, guiones y nombres funcionales; el nombre de una herramienta no sustituye la identidad SPQR de su capacidad.

| Elemento | Convención conceptual | Ejemplo |
|---|---|---|
| Contenedores | `<capa>-<servicio>` | `praetorium-wazuh`, `vigiles-suricata`, `consilium-ollama` |
| Volúmenes | `soc-<capa>-<servicio>-<tipo>` | `soc-praetorium-opensearch-data`, `soc-tribunus-thehive-data` |
| Redes | Conservar los dominios aprobados en CASTRUM. | `soc-apps`, `soc-data` |
| Certificados | Identificar capacidad y servicio; el nombre debe corresponder al nombre interno realmente utilizado. | `praetorium-opensearch-tls` |
| DNS interno | Usar alias descriptivos por servicio y mantenerlos dentro del espacio privado de nombres definido durante el despliegue. | Alias interno de OpenSearch o TheHive, sin fijar un sufijo de dominio. |

Los nombres deben evitar datos de clientes, secretos, direcciones personales o nombres de dominio públicos no aprobados. Los identificadores de cliente pertenecen a los mecanismos de tenant y autorización, no a una modificación de los nombres globales de las capas.

## 8. Persistencia

La persistencia debe distinguir los datos necesarios para recuperar el servicio de los que pueden regenerarse o perderse sin afectar la operación de largo plazo.

### Crítico

Requiere respaldo prioritario y controles estrictos de acceso:

- Índices, alertas e información histórica de PRAETORIUM.
- Estado, datos operativos y configuración persistente de Wazuh.
- Casos, evidencias y datos de investigación de TRIBUNUS.
- Estado y material de autoridad certificadora de Step-CA, en especial su clave privada.
- Configuración necesaria para reconstruir CASTRUM y los servicios de plataforma.

### Importante

Debe respaldarse para reducir el tiempo de reconstrucción y conservar la operación:

- Workflows y estado persistente de LEGATUS.
- Configuración y datos persistentes de Cortex.
- Reglas y contenido mantenido por CENTURIO.
- Material administrado de Suricata y Zeek, incluidas sus reglas.
- Configuración y material operativo de CONSILIUM que no sea regenerable.

### Temporal

Puede tener retención limitada siempre que su pérdida no elimine la única copia de datos críticos:

- Archivos temporales de ejecución.
- Cachés y datos transitorios de procesamiento.
- Logs de corta duración que ya hayan sido enviados al almacenamiento de retención definido.

Los datos persistentes deben vivir en almacenamiento durable, separado de la vida útil del contenedor. La ubicación, tecnología y dimensionamiento concreto del almacenamiento quedan fuera del alcance de este documento.

## 9. Reverse Proxy

Traefik es el punto de entrada para las interfaces que deban exponerse a usuarios autorizados. Centraliza el encaminamiento hacia los servicios publicados y la terminación TLS que se defina para esos accesos.

El proxy no reemplaza la autenticación, el RBAC ni la segmentación de red. Las interfaces administrativas y de datos deben permanecer restringidas; OpenSearch no debe exponerse directamente como interfaz pública. Las rutas publicadas y los servicios autorizados se determinarán en el diseño de implementación.

## 10. PKI y TLS

Step-CA proporciona la autoridad certificadora interna de CASTRUM para emitir certificados de servicios y habilitar comunicaciones protegidas dentro de la plataforma.

- **Emisión:** los servicios que requieran TLS reciben certificados internos asociados a sus nombres de servicio aprobados.
- **Consumo:** Traefik y los servicios de SPQR-INTELL validan y utilizan los certificados que les correspondan. Los clientes autorizados deben confiar en la autoridad interna según el diseño de cada entorno.
- **Renovación:** los certificados deben renovarse antes de su vencimiento y el ciclo debe permitir actualizar los servicios consumidores sin interrupciones no planificadas.

La clave privada de Step-CA y su estado son activos críticos. Deben protegerse mediante controles de acceso, respaldo seguro y recuperación validada. Los detalles de emisión, confianza y renovación se definirán en documentación de implementación, no aquí.

## 11. Gestión de Secretos

La estrategia inicial utiliza Docker Secrets para suministrar credenciales y material sensible a los servicios que lo requieran. Los secretos no deben almacenarse en Git ni incluirse en nombres, diagramas o registros operativos.

HashiCorp Vault se mantiene como evolución futura para necesidades avanzadas de operación MSSP y producción. No forma parte de la topología inicial ni se considera desplegado o aprobado para sustituir la estrategia actual.

La gestión de secretos debe contemplar mínimo privilegio, separación por servicio, rotación y revocación. La distribución y configuración concreta están fuera del alcance de este documento.

## 12. DNS Interno

Los servicios deben comunicarse usando nombres internos estables en vez de depender de direcciones efímeras de contenedores o exponer direcciones de datos a los usuarios.

- Los alias internos deben corresponder a la capacidad y al servicio.
- La resolución debe limitarse a los dominios de red que necesiten conocer cada servicio.
- Los nombres y certificados TLS deben mantenerse alineados.
- El acceso externo debe pasar por Traefik y utilizar únicamente nombres aprobados para el entorno.
- No se define un dominio público ni un sufijo DNS interno en esta especificación.

La tecnología y la administración concreta del DNS no están seleccionadas aquí.

## 13. Observabilidad de Plataforma

La observabilidad debe permitir conocer la salud de CASTRUM, el comportamiento de sus servicios y la integridad del flujo de telemetría, sin introducir herramientas no aprobadas.

### Medir

- CPU, memoria, disco y consumo de red de los hosts.
- Uso y crecimiento del almacenamiento persistente.
- Disponibilidad y reinicios de contenedores y servicios.
- Eventos recibidos, alertas generadas, índices y latencia de procesamiento de PRAETORIUM.
- Actividad y estado operativo de sensores VIGILES.
- Disponibilidad de TheHive, Cortex, Shuffle y los servicios de CONSILIUM.
- Vencimiento de certificados y estado de respaldos.

### Monitorear

- Saturación de recursos y espacio disponible.
- Interrupciones de ingesta o retrasos visibles en la disponibilidad de eventos.
- Fallas de servicios e integraciones entre capas.
- Accesos administrativos y eventos relevantes de seguridad.
- Fallos o errores repetidos en automatizaciones.

### Registrar

- Logs de servicios y contenedores.
- Logs del sistema operativo y auditoría de la plataforma.
- Cambios administrativos, accesos relevantes y resultados de automatizaciones.
- Evidencia necesaria para diagnosticar fallas y reconstruir eventos operativos.

La retención de logs internos de CASTRUM debe ser coherente con la política de retención de la plataforma y con la protección de datos sensibles.

## 14. Estrategia de Backups

Los respaldos deben cubrir tanto la reconstrucción de CASTRUM como los datos de negocio y seguridad que no puedan regenerarse. Se conservarán en almacenamiento independiente del host principal.

| Elemento | Frecuencia conceptual | Criticidad |
|---|---|---|
| Definiciones de despliegue y documentación operativa | Diaria y después de cambios relevantes | Alta |
| Datos persistentes de PRAETORIUM y casos de TRIBUNUS | Semanal como mínimo; ajustar según el volumen y el RPO requerido | Crítica |
| Estado y material de Step-CA y demás secretos recuperables | Respaldos protegidos y coordinados con cambios de PKI | Crítica |
| Revisión de recuperabilidad | Prueba mensual de restauración | Crítica |

La frecuencia de respaldo de datos debe revisarse contra el objetivo de punto de recuperación de 24 horas. Los respaldos deben proteger la confidencialidad, integridad y separación por cliente; los detalles del procedimiento no forman parte de esta especificación.

## 15. Disaster Recovery

Los objetivos de referencia definidos para CASTRUM son un RPO de 24 horas y un RTO de 4 horas. Deben validarse mediante pruebas de recuperación.

### Pérdida de contenedor

Recrear el servicio desde la definición y la imagen aprobadas, y validar sus dependencias, certificados y conectividad. Los datos persistentes deben sobrevivir a la pérdida del contenedor.

### Pérdida de volumen

Restaurar el almacenamiento desde el respaldo correspondiente y validar consistencia, permisos, integridad de datos e interacción con el servicio consumidor. La pérdida de cambios posteriores al último respaldo debe evaluarse contra el RPO.

### Pérdida de host

Provisionar una nueva unidad de cómputo CASTRUM, reconstruir la plataforma desde sus definiciones resguardadas, recuperar los datos críticos y restablecer certificados y secretos de forma controlada. Validar primero PRAETORIUM y el acceso a los datos; después, las integraciones con las demás capas.

La continuidad de VIGILES también depende de restablecer la visibilidad de red. La fuente de tráfico y el método de captura deberán verificarse en el entorno específico, ya que no están fijados en la arquitectura actual.

## 16. Riesgos

- **Agotamiento de recursos:** PRAETORIUM y CONSILIUM pueden competir por CPU, memoria y almacenamiento. Los perfiles son referencias que requieren pruebas con cargas representativas.
- **Punto único de falla:** concentrar servicios en un solo host simplifica la operación inicial, pero amplía el impacto de una falla de host. La distribución final no está decidida.
- **Persistencia insuficiente:** volúmenes sin respaldo o dimensionamiento adecuado pueden causar pérdida de telemetría, casos o evidencias.
- **Visibilidad incompleta de red:** VIGILES depende de que los sensores estén ubicados donde puedan observar el tráfico y de que la captura se diseñe para ese entorno.
- **Exposición de interfaces:** publicar servicios de datos o administración fuera del acceso previsto aumenta el riesgo de acceso no autorizado.
- **Compromiso de la PKI:** pérdida o exposición de la clave de Step-CA puede afectar la confianza de los servicios y la renovación de certificados.
- **Segregación MSSP insuficiente:** una separación solo nominal de redes o almacenamiento no garantiza aislamiento de datos, casos, secretos ni accesos entre clientes.
- **Desfase entre estado documental y despliegue:** la aprobación de una tecnología no demuestra que esté instalada, endurecida o validada operacionalmente.

## 17. Criterios de Aceptación

- [ ] La capacidad de CASTRUM se dimensiona con uno de los perfiles de referencia y se valida con pruebas de carga.
- [ ] Se documenta si el despliegue inicial utiliza una o varias unidades de cómputo, sin asumir alta disponibilidad no diseñada.
- [ ] Los componentes están asociados a su capacidad SPQR-INTELL y a una responsabilidad física o de servicio.
- [ ] SPECULATOR y VIGILES se representan como fuentes independientes de telemetría hacia PRAETORIUM.
- [ ] La ubicación y el método de captura de VIGILES se determinan antes de validar detección de red.
- [ ] Las redes lógicas conservan los nombres de CASTRUM y sus responsabilidades están documentadas.
- [ ] Las interfaces publicadas se centralizan mediante Traefik; las interfaces de datos y administración permanecen restringidas.
- [ ] La emisión, el consumo y la renovación de certificados internos están definidos para la implementación.
- [ ] La clave y el estado de Step-CA cuentan con protección y respaldo recuperable.
- [ ] Los datos críticos, importantes y temporales están identificados y asociados a una estrategia de persistencia.
- [ ] La frecuencia de respaldo es compatible con los objetivos RPO y RTO de referencia.
- [ ] Se valida la recuperación ante pérdida de contenedor, volumen y host.
- [ ] Se registran métricas de capacidad, salud, telemetría, auditoría y respaldos.
- [ ] Los controles de IMPERIUM cubren accesos, auditoría y separación multi-tenant.
- [ ] La especificación no introduce herramientas ni decisiones de infraestructura no aprobadas.