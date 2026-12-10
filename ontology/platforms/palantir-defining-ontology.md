# Defining an ontology in Palantir

**In one line:** Palantir ontologies are built point-and-click in Ontology Manager or Pipeline Builder — not imported from OWL or FIBO.

```mermaid
flowchart LR
  M["Model outside<br/>Protégé + FIBO"] --> OM["Ontology Manager<br/>guided helper"]
  M --> PB["Pipeline Builder<br/>ontology outputs"]
  OM --> O["Object, link,<br/>action types"]
  PB --> O
```

## Key points
- Ontology Manager: guided helper for objects, links, actions
- Pipeline Builder: objects and links as pipeline outputs
- Pipeline Builder links only join objects in the same pipeline
- Each object needs a backing dataset, primary key, title key
- No ontology-as-code: SDK reads schema, can't create it (public request)

## Compare
| Piece | Security master example |
| --- | --- |
| Object type | Security, backed by clean securities table |
| Properties | CUSIP, name, asset class |
| Link type | Security issued by Issuer |
| Action type | Flag price for review |
| Function | Price moved more than 20% |

## My view
Design first outside Palantir; FIBO is a guide, rebuilt by hand.

## Open questions
- Has Palantir added schema write APIs since?

## Sources
[Create an object type](https://palantir.com/docs/foundry/object-link-types/create-object-type/) · [Pipeline Builder ontology outputs](https://www.palantir.com/docs/foundry/pipeline-builder/outputs-add-ontology-output) · [SDK request](https://github.com/palantir/foundry-platform-python/issues/318)

*Last reviewed: 2026-12-10*
