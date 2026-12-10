# Ontology vs knowledge graph

**In one line:** the ontology is the blueprint; the knowledge graph is the data built to it — and it needn't live in a graph database.

```mermaid
flowchart TB
  O["Ontology<br/>Security, Issuer, Listing"] --> Q{"Need many hops,<br/>reasoning or cross-platform?"}
  Q -->|"No"| T["Ontology over tables<br/>Palantir, semantic layer, virtual graph"]
  Q -->|"Yes"| G["Dedicated graph database"]
```

## Key points
- Ontology alone answers nothing; it needs data attached
- In Palantir, ontology + objects already acts as the graph
- Virtual graphs (Timbr, Stardog) avoid copying data
- Lookups and totals: semantic layer over tables is enough
- A separate graph adds another copy to keep in sync

## Compare
| Dedicated graph pays off for | Example |
| --- | --- |
| Many-hop relationships | Fund → holding → issuer → ultimate parent |
| Reasoning | Inferring asset class from properties (OWL) |
| Many platforms | Databricks + Snowflake + vendors |
| Open sharing | FIBO-based exchange |
| Lineage and impact | Brownfield change analysis |

## My view
Start with the ontology over tables; add a graph only for a real use case.

## Open questions
- When do issuer hierarchies (GLEIF parent data) justify a graph?

*Last reviewed: 2026-12-10*
