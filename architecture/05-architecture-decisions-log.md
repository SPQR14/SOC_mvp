# SPQR-INTELL: Registro de Decisiones Arquitectónicas

> Registro cronológico de decisiones arquitectónicas.

---

# ADR-001

## CASTRUM: Local-First Strategy (superseded by ADR-016)

Estado:

Superseded by ADR-016

Referencia:

[ADR-001-SUP-local-first-strategy.md](adr/ADR-001-SUP-local-first-strategy.md)

---

# ADR-002

## CASTRUM: Docker Compose Platform

Estado:

✅ Accepted

Referencia:

[ADR-002-docker-compose-platform.md](adr/ADR-002-docker-compose-platform.md)

---

# ADR-003

## CASTRUM: No Kubernetes Initially

Estado:

✅ Accepted

Referencia:

[ADR-003-no-kubernetes-initially.md](adr/ADR-003-no-kubernetes-initially.md)

---

# ADR-004

## PRAETORIUM: Wazuh as Primary SIEM

Estado:

✅ Accepted

Referencia:

[ADR-004-wazuh-as-primary-siem.md](adr/ADR-004-wazuh-as-primary-siem.md)

---

# ADR-005

## PRAETORIUM: OpenSearch Data Platform

Estado:

Partially superseded by ADR-019; OpenSearch remains approved as the data platform.

Referencia:

[ADR-005-PAR-opensearch-as-data-platform.md](adr/ADR-005-PAR-opensearch-as-data-platform.md)

---

# ADR-006

## VIGILES: Suricata and Zeek

Estado:

✅ Accepted

Referencia:

[ADR-006-suricata-zeek-stack.md](adr/ADR-006-suricata-zeek-stack.md)

---

# ADR-007

## TRIBUNUS: TheHive and Cortex

Estado:

✅ Accepted

Referencia:

[ADR-007-thehive-cortex-ir.md](adr/ADR-007-thehive-cortex-ir.md)

---

# ADR-008

## LEGATUS: Shuffle as SOAR

Estado:

✅ Accepted

Referencia:

[ADR-008-shuffle-as-soar.md](adr/ADR-008-shuffle-as-soar.md)

---

# ADR-009

## CONSILIUM: Ollama Self-Hosted in Cloud

Estado:

Superseded by ADR-018

Referencia:

[ADR-009-SUP-local-ai-with-ollama.md](adr/ADR-009-SUP-local-ai-with-ollama.md)

---

# ADR-010

## CONSILIUM: Multi-Agent Architecture

Estado:

✅ Accepted

Referencia:

[ADR-010-multi-agent-architecture.md](adr/ADR-010-multi-agent-architecture.md)

---

# ADR-011

## CONSILIUM: RAG Mandatory

Estado:

✅ Accepted

Referencia:

[ADR-011-rag-mandatory.md](adr/ADR-011-rag-mandatory.md)

---

# Decisiones Pendientes

## ADR-012

CONSILIUM / TABULARIUS: Vector Database Selection

Pendiente.

Referencia:

[ADR-012-vector-database-selection.md](adr/ADR-012-vector-database-selection.md)

---

## ADR-013

CONSILIUM: Embedding Model Strategy

Pendiente.

Referencia:

[ADR-013-embedding-model-strategy.md](adr/ADR-013-embedding-model-strategy.md)

---

## ADR-014

CASTRUM: Cloud Development and Testing Strategy

Pendiente.

Referencia:

[ADR-014-cloud-development-and-testing-strategy.md](adr/ADR-014-cloud-development-and-testing-strategy.md)

---

## ADR-015

TRIBUNUS / LEGATUS: Threat Intelligence Platform Selection

Pendiente.

Referencia:

[ADR-015-threat-intelligence-platform-selection.md](adr/ADR-015-threat-intelligence-platform-selection.md)

---

# ADR-016

## CASTRUM: Cloud First Strategy

Estado:

✅ Accepted

Referencia:

[ADR-016-cloud-first-strategy.md](adr/ADR-016-cloud-first-strategy.md)

---

# ADR-017

## SPQR-INTELL Platform Nomenclature

Estado:

✅ Accepted

Referencia:

[ADR-017-platform-nomenclature.md](adr/ADR-017-platform-nomenclature.md)

---

# ADR-018

## CONSILIUM: Foundation Model API

Estado:

✅ Accepted

Referencia:

[ADR-018-consilium-foundation-model-api.md](adr/ADR-018-consilium-foundation-model-api.md)

Alcance adicional: el acceso a nubes de clientes se media mediante conectores aislados por tenant; el modelo no recibe credenciales ni accede directamente a sus cuentas.

---

# ADR-019

## PRAETORIUM: Wazuh Dashboard as MVP Interface

Estado:

✅ Accepted; compatibility validation is required before production.

Referencia:

[ADR-019-wazuh-dashboard-mvp-interface.md](adr/ADR-019-wazuh-dashboard-mvp-interface.md)