# Ontology for engineering agents

**In one line:** grounding coding agents in an ontology gives them precise rules that scattered documents can't.

```mermaid
flowchart TB
  O["One ontology"] --> B["Business users<br/>ask questions"]
  O --> E["Engineering agents<br/>build pipelines"]
  O --> C["Change analysis<br/>before release"]
```

## Key points
- Most AI pipeline errors are missing context, not bad code
- Example: identifiers have validity dates, so history is kept
- Referencing isn't enforcing: validate output against the ontology
- Give agents a lookup tool, not the whole ontology
- Stale ontology produces confidently wrong pipelines

## My view
The ontology becomes the contract between business meaning and engineering.

*Last reviewed: 2026-12-09*
