# Palantir

**In one line:** US software company whose Foundry/AIP platforms present data as business objects that people and AI can query and act on.

```mermaid
flowchart TB
  S["Source systems"] --> D["Data layer<br/>pipelines, versioned datasets"]
  D --> O["Ontology layer<br/>objects, links, actions"]
  O --> A["Apps and AI agents (AIP)"]
```

## Key points
- Products: Gotham (defense), Foundry (commercial), AIP (AI, 2023), Apollo (deploy)
- Object types backed by datasets; links from matching keys
- Pipelines hold golden-copy rules; full lineage and branching
- Ontology replaces a separate KG + semantic layer inside Palantir
- Does not design the model or fix bad data for you

## Compare
| | Knowledge graph (RDF/OWL) | Palantir ontology |
| --- | --- | --- |
| Storage | Graph database | Tables + business layer |
| Reasoning | OWL inference | None |
| Portability | Open standards | Platform-bound |
| Strength | Shared meaning | Operations, actions |

## My view
Faster for enterprises, paid for with cost and lock-in.

## Sources
[Palantir platform overview](https://palantir.com/docs/foundry/platform-overview/overview/)

*Last reviewed: 2026-12-09*
