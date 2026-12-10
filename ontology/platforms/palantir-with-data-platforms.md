# Palantir with Databricks and Snowflake

**In one line:** data and governance stay in Databricks or Snowflake; Palantir sits on top as the ontology and agent layer.

```mermaid
flowchart TB
  A["Palantir ontology + AIP agents"] -->|"virtual tables: read in place"| B["Databricks / Snowflake tables"]
  B --- G["Unity Catalog / Horizon<br/>permissions enforced"]
  A -->|"compute pushdown: write back"| B
```

## Key points
- Virtual tables point to source tables; no bulk copy
- Unity Catalog permissions enforced inside Palantir
- Pipelines can run on Databricks compute, write back to Unity Catalog
- Partnerships: Databricks (2025), Snowflake (Oct 2025)
- Palantir still indexes ontology objects: less duplication, not zero

## My view
Default to platform-native; add Palantir when workflows and actions justify it.

## Sources
[Palantir virtual tables](https://www.palantir.com/docs/foundry/data-integration/virtual-tables/) · [Databricks + Palantir playbook](https://www.databricks.com/dataaisummit/session/governed-data-operational-decisions-customer-playbook-databricks-and)

*Last reviewed: 2026-12-09*
