# ADR-019: PRAETORIUM Wazuh Dashboard as MVP Interface

## Estado

Accepted; compatibility validation is required before production.

## Contexto

PRAETORIUM needs a clear, single interface for the MVP. Existing documents referred to both Wazuh Dashboard and OpenSearch Dashboards without defining whether these were separate deployments or interchangeable names.

Wazuh is the selected primary SIEM in ADR-004, and OpenSearch remains the approved data and search platform in ADR-005. Wazuh documents its Dashboard as the interface for security event visualization, vulnerability and FIM views, compliance, and Wazuh administration. OpenSearch Dashboards is the general interface for searching, visualizing, and managing OpenSearch data.

The official Wazuh deployment documentation describes Wazuh Indexer as part of its central stack. SPQR-INTELL has selected OpenSearch instead, so compatibility between the selected Wazuh Dashboard and the project's exact OpenSearch version and configuration must not be assumed.

## Decisión

- Use Wazuh Dashboard as the single PRAETORIUM interface in the MVP.
- Do not deploy standalone OpenSearch Dashboards as a second interface in the MVP.
- Keep OpenSearch as the approved data and search platform; this decision does not select Wazuh Indexer or replace ADR-005's backend choice.
- Require a pre-production integration test for the exact Wazuh and OpenSearch versions, authentication and permissions, Wazuh API access, event searches, and the required SOC workflows.
- If the integration test fails, revisit this ADR and the backend decision before production; do not silently substitute a different indexer or deploy both interfaces as a workaround.

## Consecuencias

- SOC analysts use Wazuh's security-specific visualizations and management workflows from one primary console.
- Avoids duplicating dashboard deployments, access policies, TLS endpoints, and operating procedures in the MVP.
- Generic OpenSearch Dashboards capabilities are not separately available in the MVP; additional OpenSearch-specific workflows must be met through Wazuh Dashboard or considered in a future decision.
- Compatibility with the selected standalone OpenSearch backend is a production gate and must be documented with tested versions and results.
- The selected dashboard is an open-source component; no managed commercial dashboard is introduced.

## Alternativas Consideradas

### OpenSearch Dashboards como única interfaz

Would preserve the UI selection stated in ADR-005 and provide the general OpenSearch interface, but does not by itself provide Wazuh-specific dashboards and management workflows.

### Ambas interfaces

Could separate Wazuh operations from general OpenSearch exploration, but duplicates access, TLS, maintenance, and user workflows. It is not justified for the MVP without distinct validated use cases and backend compatibility testing.

## Referencias

- [Wazuh components](https://documentation.wazuh.com/current/getting-started/components.html)
- [Wazuh Dashboard installation](https://documentation.wazuh.com/current/installation-guide/wazuh-dashboard/index.html)
- [OpenSearch Dashboards documentation](https://docs.opensearch.org/latest/dashboards/)
