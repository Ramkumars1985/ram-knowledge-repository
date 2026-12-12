---
layout: note
title: "Course overview"
area: knowledge-graphs
section: Course overview
order: 1
seq: 1
summary: "A knowledge graph links facts about things through named relationships; this course builds one from RDF to OWL."
reviewed: 2026-12-12
---

```mermaid
flowchart LR
  NA["Neil Armstrong"] -->|"is a"| AS["Astronaut"]
  NA -->|"is a"| TP["Test pilot"]
  AS -->|"is a"| P["Person"]
  NA -->|"crew member of"| A11["Apollo 11"]
  A11 -->|"is a"| SM["Space mission"]
  BA["Buzz Aldrin"] -->|"crew member of"| A11
  MC["Michael Collins"] -->|"crew member of"| A11
```

## Key points
- A **knowledge graph** connects things (Neil Armstrong, Apollo 11) through named relationships
- Facts include types (*is a*), links (*crew member of*) and values (born 5 August 1930)
- The **Semantic Web stack** layers web basics, RDF, RDFS, OWL and SKOS, rules, SPARQL and trust
- Most applications use only part of the stack
- **Linked Data** uses a small selection of these technologies

## Course map

| Lecture | Topic | Covers |
| --- | --- | --- |
| 1 | Knowledge graphs in the Web of Data | Data, information, knowledge · representing knowledge · Semantic Web · Linked Data |
| 2 | Basic semantic technologies | Identifying things · RDF · Turtle · RDFS · inference |
| 3 | Querying RDF with SPARQL | SPARQL queries · DBpedia · Wikidata · RDF databases |
| 4 | Knowledge representation with ontologies | Logic · description logics · OWL · designing an ontology |
| 5 | Knowledge graph applications | Programming · visualization · analytics |
| 6 | Advanced applications | Embeddings · completion · mappings and alignment · semantic search |

## Course books

| Book | Access |
| --- | --- |
| Heath and Bizer, *Linked Data: Evolving the Web into a Global Data Space* (2011) | Free HTML at [linkeddatabook.com](http://linkeddatabook.com/editions/1.0/) |
| Hitzler, Krötzsch and Rudolph, *Foundations of Semantic Web Technologies* (2009) | Paid; resources at [semantic-web-book.org](http://semantic-web-book.org/) |

## Sources
Knowledge Graphs (openHPI 2020), Lecture 0.0 Overview, Prof. Harald Sack and Dr. Mehwish Alam
