# The semantic layer

**In one line:** a layer between people (or AI) and the data platform that turns questions into correct queries using business meaning.

```mermaid
flowchart LR
  U["User or AI agent"] --> O["Ontology /<br/>semantic layer"]
  O --> Q["SQL or graph query"]
  Q --> P["Data platform<br/>Databricks, Snowflake"]
  P --> A["Answer in<br/>plain language"]
```

## Key points
- Understands terms: "Apple" = Issuer, "hold" = Holding links
- Generates the query from the ontology's mapping to tables
- Checks permissions, runs on the data platform
- Good platforms also take governed **actions**, not just answer
- One definition serves dashboards, apps and AI alike

## My view
Answer quality depends more on ontology design than on the model.

## Open questions
- How small can the model be with a strong ontology?

*Last reviewed: 2026-12-09*
