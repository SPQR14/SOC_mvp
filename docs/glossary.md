# Glosario de siglas y términos — SPQR-INTELL

Este glosario define siglas, abreviaturas y términos técnicos usados en la documentación de SPQR-INTELL, con énfasis en VIGILES y la captura de tráfico. Las definiciones describen su uso dentro del proyecto; no implican que una capacidad o tecnología esté desplegada o aprobada.

## Siglas y abreviaturas

| Sigla | Desarrollo | Significado en SPQR-INTELL |
|---|---|---|
| ADR | Architecture Decision Record | Registro de Decisión de Arquitectura. Documenta el contexto, las opciones, la decisión y sus consecuencias; su estado indica si la decisión está aprobada o pendiente. |
| API | Application Programming Interface | Interfaz de Programación de Aplicaciones. CONSILIUM consumirá el modelo fundacional mediante una API; el proveedor y endpoint siguen pendientes. |
| AWS | Amazon Web Services | Proveedor cloud considerado para la estrategia Cloud First; su selección sigue pendiente. |
| C2 | Command and Control | Comunicación de mando y control usada por una actividad maliciosa para comunicarse con infraestructura externa. VIGILES busca detectar señales de este comportamiento. |
| CPU | Central Processing Unit | Procesador asignado a sensores y servicios; se usa como medida de capacidad de cómputo. |
| DGA | Domain Generation Algorithm | Algoritmo de generación de dominios. VIGILES puede buscar patrones de dominios generados que sean indicativos de actividad maliciosa. |
| DNS | Domain Name System | Sistema que resuelve nombres de dominio; sus consultas y respuestas son una fuente de telemetría de red. |
| EPS | Events Per Second | Eventos por segundo. Medida del ritmo de eventos que procesa o ingiere la plataforma; no equivale por sí sola a paquetes por segundo. |
| GB | Gigabyte | Unidad de capacidad usada para dimensionar almacenamiento y recursos. |
| GCP | Google Cloud Platform (Google Cloud) | Proveedor cloud considerado para la estrategia Cloud First; su selección sigue pendiente. |
| GDPR | General Data Protection Regulation | Reglamento General de Protección de Datos de la Unión Europea; su aplicabilidad debe evaluarse para cada tenant y tratamiento. |
| GPU | Graphics Processing Unit | Procesador especializado para cómputo paralelo. No se dimensionará CASTRUM para inferencia local de modelos, ya que CONSILIUM usará una API. |
| HTTP | Hypertext Transfer Protocol | Protocolo de aplicación web. Sus metadatos pueden aportar contexto a la detección de red. |
| HTTPS | Hypertext Transfer Protocol Secure | HTTP protegido con TLS. La visibilidad de contenido puede estar limitada por el cifrado; no debe asumirse inspección del contenido. |
| ICMP | Internet Control Message Protocol | Protocolo de control y diagnóstico de redes; su tráfico puede servir como contexto de detección. |
| IDS | Intrusion Detection System | Sistema de Detección de Intrusiones. Suricata cumple funciones IDS dentro de VIGILES. |
| IP | Internet Protocol | Protocolo de Internet; una dirección IP identifica un origen o destino de red en eventos y análisis. |
| IOC | Indicator of Compromise | Indicador de Compromiso, como una dirección IP, dominio o hash asociado con actividad maliciosa. |
| IR | Incident Response | Respuesta a Incidentes; en SPQR-INTELL corresponde a la capacidad de TRIBUNUS. |
| LAN | Local Area Network | Red de Área Local; en el blueprint se usa para representar el entorno de laboratorio conectado al sensor. |
| LDAP | Lightweight Directory Access Protocol | Protocolo para consultar y administrar servicios de directorio; puede aportar telemetría de autenticación y actividad de red. |
| LFPDPPP | Ley Federal de Protección de Datos Personales en Posesión de los Particulares | Marco mexicano de protección de datos personales considerado para SPQR-INTELL; su aplicación y obligaciones deben validarse por tratamiento y cliente. |
| LLM | Large Language Model | Modelo de Lenguaje Grande. Modelo fundacional que CONSILIUM consumirá mediante API una vez seleccionado el proveedor y modelo. |
| LR | Left to Right | Instrucción de Mermaid para orientar un diagrama de izquierda a derecha; no es una sigla arquitectónica de SPQR-INTELL. |
| LTS | Long-Term Support | Soporte de Largo Plazo. Etiqueta de versiones que reciben mantenimiento extendido; se prioriza para sistemas base cuando corresponda. |
| MSSP | Managed Security Service Provider | Proveedor de Servicios Administrados de Seguridad. SPQR-INTELL busca evolucionar hacia un servicio MSSP multi-tenant. |
| MVP | Minimum Viable Product | Producto Mínimo Viable. Alcance inicial que permite validar las capacidades esenciales; no significa que todo el diseño futuro esté implementado. |
| NDR | Network Detection and Response | Detección y Respuesta de Red. Capacidad de VIGILES para analizar telemetría de red y aportar alertas y contexto a la respuesta. |
| On-premise | On-premises deployment | Modalidad de despliegue en infraestructura operada en las instalaciones del cliente. SPQR-INTELL evalúa ofrecerla a clientes con restricciones de uso de la nube; no está aprobada ni diseñada. |
| PAR | Partially superseded | Etiqueta de nombre de archivo para un ADR parcialmente supersedido: una parte de la decisión fue reemplazada, pero las partes restantes siguen vigentes. |
| QA | Quality Assurance | Aseguramiento de Calidad. En CONSILIUM, ARCHITECTUS apoya la validación de calidad de detecciones y artefactos. |
| RAM | Random Access Memory | Memoria de Acceso Aleatorio; recurso usado para dimensionar sensores y servicios. |
| RAG | Retrieval-Augmented Generation | Generación Aumentada por Recuperación. Requisito arquitectónico obligatorio para agentes de CONSILIUM que consultan conocimiento documental; su implementación requiere resolver las decisiones pendientes de base vectorial y embeddings. |
| RDP | Remote Desktop Protocol | Protocolo de Escritorio Remoto; su actividad es una fuente de telemetría para detección de red. |
| RPO | Recovery Point Objective | Objetivo de Punto de Recuperación; pérdida máxima de datos, expresada como tiempo, que se define para un servicio. |
| RTO | Recovery Time Objective | Objetivo de Tiempo de Recuperación; tiempo máximo objetivo para restaurar un servicio después de una interrupción. |
| SIEM | Security Information and Event Management | Gestión de Información y Eventos de Seguridad. PRAETORIUM integra capacidades SIEM con la plataforma de datos de seguridad. |
| SMB | Server Message Block | Protocolo para compartir archivos y recursos de red; sus comunicaciones pueden aportar señales de actividad lateral. |
| SOC | Security Operations Center | Centro de Operaciones de Seguridad. SPQR-INTELL es la plataforma que apoya las operaciones del SOC. |
| SPAN | Switched Port Analyzer | Función de duplicación de tráfico en un switch físico para entregarlo a un sensor. Se considera para laboratorios o redes físicas autorizadas, no como mecanismo cloud predeterminado. |
| SSD | Solid-State Drive | Unidad de Estado Sólido; tipo de almacenamiento indicado en los perfiles de capacidad. |
| SSH | Secure Shell | Protocolo de acceso remoto seguro; sus conexiones pueden ser una fuente de telemetría de red. |
| SUP | Superseded | Etiqueta de nombre de archivo para un ADR reemplazado por una decisión posterior; identifica un registro histórico que ya no está vigente. |
| TAP | Test Access Point | Dispositivo físico que copia tráfico de un enlace de red hacia un sensor. Su uso depende del acceso autorizado y de la topología física. |
| TB | Terabyte | Unidad de capacidad de almacenamiento usada en el dimensionamiento. En diagramas Mermaid, `TB` también puede ser una instrucción de orientación (“de arriba hacia abajo”), no una sigla del proyecto. |
| TLS | Transport Layer Security | Protocolo que protege comunicaciones mediante cifrado. Puede limitar la inspección de contenido y debe considerarse al definir la visibilidad de VIGILES. |
| vCPU | Virtual Central Processing Unit | Unidad virtual de cómputo asignada a una instancia cloud; su disponibilidad y rendimiento dependen del proveedor y del tipo de instancia. |

## Nombres de capas relacionados

Estos nombres son identificadores oficiales de capacidades de SPQR-INTELL, no siglas que deban expandirse:

| Nombre | Significado dentro del proyecto |
|---|---|
| **VIGILES** | Capa de detección y visibilidad de red; utiliza Suricata y Zeek. |
| **PRAETORIUM** | Security Data Platform que recibe y hace disponibles los eventos para búsqueda y análisis. |
| **CENTURIO** | Motor e ingeniería de detección que consume datos de seguridad para desarrollar y validar detecciones. |
| **TRIBUNUS** | Capa de respuesta a incidentes, investigación y gestión de casos. |
| **CONSILIUM** | Capa de inteligencia artificial multiagente que apoya las operaciones del SOC. |

## Términos de inteligencia artificial

| Término | Significado en SPQR-INTELL |
|---|---|
| **Modelo fundacional** | Modelo de propósito general consumido por CONSILIUM mediante una API; proveedor, endpoint y modelo siguen pendientes de selección. |
| **Endpoint de API** | Punto de acceso del proveedor mediante el cual la aplicación envía solicitudes al modelo y recibe respuestas. Su región, controles y condiciones de datos deben validarse. |
| **Skill por agente** | Definición de aplicación que establece propósito, instrucciones, herramientas permitidas, fuentes de datos, formatos, aprobaciones y pruebas para un agente. No sustituye los controles de autorización de la plataforma. |
| **Embedding** | Representación numérica de un documento o consulta usada para buscar conocimiento semánticamente en RAG. El modelo y la estrategia de embeddings siguen pendientes por ADR-013. |

## Agentes de CONSILIUM relacionados

Estos son nombres de agentes, no siglas:

| Nombre | Función en el proyecto |
|---|---|
| **OPTIO** | Apoya el triaje y la priorización. |
| **EXPLORATOR** | Apoya threat hunting e investigación de incidentes. |
| **ARCHITECTUS** | Apoya ingeniería de detección y validación de calidad. |
| **SCRIBA** | Apoya la generación de reportes. |
| **TABULARIUS** | Apoya la recuperación de conocimiento y RAG. |

## Interpretación de estados

- **Aprobado:** decisión vigente para el alcance indicado; no confirma por sí sola que esté desplegada.
- **Evaluación futura:** opción no aprobada que podría analizarse en la etapa indicada por Technology Stack.
- **Pendiente:** decisión o validación necesaria que todavía no se ha completado.
- **Desplegado/validado:** implementado y comprobado en el entorno señalado; no debe inferirse a partir de un blueprint.
