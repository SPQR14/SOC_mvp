> **Estado:** propuesta histórica. La fuente normativa vigente es [10-platform-nomenclature.md](../../architecture/10-platform-nomenclature.md), conforme a ADR-017.

# Arquitectura de Producto y Nomenclatura: SPQR-INTELL

**Producto:** SPQR-INTELL (*Autonomous & AI-Native Security Operations Platform*)  
**Propósito:** Definir la identidad comercial, jerarquía operativa y nomenclatura de cada módulo de la plataforma SOC y su agente de auditoría, inspirada en la estructura militar del Imperio Romano.

> **Estado de implementación:** SPECULATOR corresponde a la capacidad de inteligencia de endpoints. Su implementación actual es Wazuh Agent; el agente propio de kernel descrito en esta propuesta es una posible evolución futura, no un componente del MVP.

---

## 1. Mapeo de Componentes por Rangos Militares Romanos

| Componente Técnico | Nombre de Producto (Rango Romano) | Justificación Histórica y Rol Operativo |
| :--- | :--- | :--- |
| **Agente de Endpoint (propuesta futura de Kernel Windows)** | **SPECULATOR** *(Explorador / Espía Imperial)* | Los *Speculatores* eran la unidad de reconocimiento de élite y contrainteligencia que operaba infiltrada y reportaba directamente al mando. Representa la capacidad de vigilar procesos, red y archivos en endpoints; el agente propio en Ring 0 descrito aquí es una propuesta futura. |
| **Sensores de Red (Suricata + Zeek)** | **VIGILES** *(Guardia Nocturna y Patrulla)* | Los *Vigiles Urbani* patrullaban las calles de Roma día y noche vigilando incendios y amenazas. Aquí inspeccionan continuamente el tráfico de red (IDS y metadatos) buscando intrusiones. |
| **SIEM Core (Wazuh + OpenSearch)** | **PRAETORIUM** *(Cuartel General de Campaña)* | El *Praetorium* era el centro neurálgico del campamento romano donde confluían todos los mensajes de los exploradores y se almacenaban los registros oficiales de la legión. |
| **Motor de Detección (Sigma + ATT&CK)** | **CENTURIO** *(Centurión)* | El *Centurio* era la columna vertebral táctica que mantenía la disciplina y aplicaba las reglas de combate en primera línea. Evalúa cada evento contra las reglas de detección para decidir si hay amenaza. |
| **Incident Response (TheHive + Cortex)** | **TRIBUNUS** *(Tribuno Militar)* | Los *Tribuni* investigaban incidentes graves, administraban justicia militar y coordinaban a las cohortes en crisis. Gestiona los casos, preserva evidencias y enriquece los IOCs. |
| **SOAR (Shuffle)** | **LEGATUS** *(Legado de Legión)* | El *Legatus* comandaba toda la legión y ejecutaba las órdenes operativas de contención y respuesta rápida bajo la autoridad del alto mando. |
| **Capa de IA (Orquestador + Agentes)** | **CONSILIUM** *(Estado Mayor / Consejo de Guerra)* | El *Consilium Principis* asesoraba al emperador con especialistas en distintas áreas antes de tomar decisiones críticas. Dentro de este módulo, cada agente tiene su propio rango:<br>• **Triage Agent → OPTIO** (Segundo al mando del centurión; filtra y prioriza las alertas iniciales).<br>• **Threat Hunter e investigación de incidentes → EXPLORATOR** (Caballería ligera de exploración avanzada; realiza hunting e investigación de incidentes).<br>• **Ingeniería de detección y QA → ARCHITECTUS** (Ingeniero militar; diseña y valida reglas Sigma y otras detecciones).<br>• **Reporting Agent → SCRIBA** (Escriba oficial de la legión; redacta las crónicas técnicas y los informes ejecutivos).<br>• **Knowledge Agent → TABULARIUS** (Archivero imperial; custodia los runbooks, la memoria histórica y el RAG). |
| **Gobierno, Multi-Tenancy y RBAC** | **IMPERIUM** *(Mando Supremo y Jurisdicción)* | El *Imperium* definía la autoridad legal, el control territorial y las leyes sobre las provincias (tus *tenants* o clientes en el modelo MSSP), asegurando cumplimiento, SLAs y segregación estricta. |
| **Infraestructura Base (Docker, Traefik, Step-CA)** | **CASTRUM** *(Campamento Fortificado)* | El *Castrum* era la fortaleza modular que los romanos construían en cualquier terreno con el mismo plano exacto. Representa una arquitectura *Container-First* y *Cloud-Agnostic*, desplegable en AWS o GCP. Los entornos locales quedan para desarrollo y pruebas, no como plataforma inicial. |

---

## 2. Arquitectura Visual de Marca

```mermaid
flowchart TB
    subgraph Perimeter ["Perímetro y Telemetría"]
        S["SPECULATOR<br/>(Wazuh Agent actual; Kernel Agent futuro)"]
        V["VIGILES<br/>(Suricata + Zeek NDR)"]
    end

    subgraph Platform ["CASTRUM (Infraestructura Base)"]
        K["Ubuntu Server, Docker Compose, Traefik, Step-CA"]
    end

    subgraph Core ["Capacidades Operativas"]
        P["PRAETORIUM<br/>(SIEM: Wazuh + OpenSearch; ClickHouse en roadmap)"]
        C["CENTURIO<br/>(Motor de Detección Sigma / ATT&CK)"]
        T["TRIBUNUS<br/>(Incident Response: TheHive + Cortex)"]
        L["LEGATUS<br/>(SOAR: Shuffle)"]
    end

    subgraph Intelligence ["CONSILIUM (Capa Multiagente IA)"]
        O["OPTIO (Triage)"]
        E["EXPLORATOR (Hunting e investigación)"]
        A["ARCHITECTUS (Detección y QA)"]
        SC["SCRIBA (Reporting)"]
        TB["TABULARIUS (Knowledge/RAG)"]
    end

    G["IMPERIUM<br/>(Gobierno, Multi-Tenancy, RBAC & Compliance)"]

    S & V --> P
    K --> P & C & T & L
    P <--> C
    C --> T
    T <--> L
    P & T & L <--> Intelligence
    G -.-> Perimeter & Core & Intelligence
```

---

## 3. Narrativa Comercial (Elevator Pitch)

> *"SPECULATOR obtiene telemetría de los endpoints mediante Wazuh Agent en el MVP, mientras VIGILES patrulla la red. La telemetría converge en PRAETORIUM, donde CENTURIO detecta anomalías. Ante un incidente, CONSILIUM apoya el triaje y el análisis junto con TRIBUNUS; LEGATUS ejecuta la contención automatizada bajo el gobierno de IMPERIUM. El agente de kernel propio permanece como una posible evolución futura."*