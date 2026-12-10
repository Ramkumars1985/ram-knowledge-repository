# Brownfield impact analysis

**In one line:** link a business ontology to column-level lineage, and AI can explain a change's impact in business terms.

```mermaid
flowchart LR
  V["Vendor feeds"] --> G["Golden-copy<br/>pipeline"] --> P["Closing price<br/>column"]
  P --> N["NAV calc"]
  P --> R["Risk dashboards"]
  P --> S["Client statements"]
```

## Key points
- Two layers: business ontology + technical lineage graph, linked
- Upstream and downstream traced by the graph; AI explains impact
- Lineage harvested from Unity Catalog, dbt, OpenLineage, SQL parsing
- Blind spots: stored procedures, dynamic SQL, Excel, external users
- Logic changes need data comparison tests, not just lineage

## My view
Business-aware impact ("affects NAV") beats technical lineage ("A feeds B").

*Last reviewed: 2026-12-09*
