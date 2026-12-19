---
layout: note
title: "3.0 Overview: querying RDF with SPARQL"
area: knowledge-graphs
section: "Lecture 3 · Querying RDF with SPARQL"
order: 0
seq: 30
summary: "Lecture 3 teaches SPARQL, the query language for RDF: from simple patterns to complex queries on DBpedia and Wikidata, then how triple stores keep the data."
reviewed: 2026-12-19
---

<div class="figure" markdown="0">
<svg viewBox="0 0 640 312" role="img" aria-label="Roadmap of lecture 3: part 3.1, two excursions on DBpedia and Wikidata, parts 3.2 to 3.4 on more complex queries, 3.5 RDF databases and 3.6 SPARQL beyond querying" style="width:100%;max-width:640px;font-family:Inter,system-ui,sans-serif">
<defs><marker id="m30" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0 0L10 5L0 10z" fill="#534AB7"/></marker></defs>
<rect x="12" y="16" width="192" height="70" rx="9" fill="#EEEDFE" stroke="#7F77DD"/><text x="108" y="38" text-anchor="middle" font-size="12" font-weight="600" fill="#7F77DD">3.1</text><text x="108" y="60" text-anchor="middle" font-size="15" font-weight="600" fill="#26215C">How to query</text><text x="108" y="77" text-anchor="middle" font-size="13" fill="#3C3489">SELECT, WHERE, FILTER</text>
<rect x="228" y="16" width="192" height="70" rx="9" fill="none" stroke="#B4B2A9" stroke-dasharray="5 4"/><text x="324" y="38" text-anchor="middle" font-size="12" font-weight="600" fill="#888780">Excursion 2</text><text x="324" y="60" text-anchor="middle" font-size="15" font-weight="600" fill="#444441">DBpedia</text><text x="324" y="77" text-anchor="middle" font-size="13" fill="#5F5E5A">Wikipedia as a graph</text>
<rect x="444" y="16" width="192" height="70" rx="9" fill="none" stroke="#B4B2A9" stroke-dasharray="5 4"/><text x="540" y="38" text-anchor="middle" font-size="12" font-weight="600" fill="#888780">Excursion 3</text><text x="540" y="60" text-anchor="middle" font-size="15" font-weight="600" fill="#444441">Wikidata</text><text x="540" y="77" text-anchor="middle" font-size="13" fill="#5F5E5A">the second example graph</text>
<path d="M206 51 H224" stroke="#534AB7" stroke-width="1.5" marker-end="url(#m30)"/><path d="M422 51 H440" stroke="#534AB7" stroke-width="1.5" marker-end="url(#m30)"/>
<path d="M540 88 V105 H108 V120" fill="none" stroke="#534AB7" stroke-width="1.5" marker-end="url(#m30)"/>
<rect x="12" y="124" width="192" height="70" rx="9" fill="#EEEDFE" stroke="#7F77DD"/><text x="108" y="146" text-anchor="middle" font-size="12" font-weight="600" fill="#7F77DD">3.2</text><text x="108" y="168" text-anchor="middle" font-size="15" font-weight="600" fill="#26215C">Complex queries</text><text x="108" y="185" text-anchor="middle" font-size="13" fill="#3C3489">with SPARQL</text>
<rect x="228" y="124" width="192" height="70" rx="9" fill="#EEEDFE" stroke="#7F77DD"/><text x="324" y="146" text-anchor="middle" font-size="12" font-weight="600" fill="#7F77DD">3.3</text><text x="324" y="168" text-anchor="middle" font-size="15" font-weight="600" fill="#26215C">More complex queries</text><text x="324" y="185" text-anchor="middle" font-size="13" fill="#3C3489">with SPARQL</text>
<rect x="444" y="124" width="192" height="70" rx="9" fill="#EEEDFE" stroke="#7F77DD"/><text x="540" y="146" text-anchor="middle" font-size="12" font-weight="600" fill="#7F77DD">3.4</text><text x="540" y="168" text-anchor="middle" font-size="15" font-weight="600" fill="#26215C">Subqueries</text><text x="540" y="185" text-anchor="middle" font-size="13" fill="#3C3489">and property paths</text>
<path d="M206 159 H224" stroke="#534AB7" stroke-width="1.5" marker-end="url(#m30)"/><path d="M422 159 H440" stroke="#534AB7" stroke-width="1.5" marker-end="url(#m30)"/>
<path d="M540 196 V213 H108 V228" fill="none" stroke="#534AB7" stroke-width="1.5" marker-end="url(#m30)"/>
<rect x="12" y="232" width="192" height="70" rx="9" fill="#EEEDFE" stroke="#7F77DD"/><text x="108" y="254" text-anchor="middle" font-size="12" font-weight="600" fill="#7F77DD">3.5</text><text x="108" y="276" text-anchor="middle" font-size="15" font-weight="600" fill="#26215C">RDF databases</text><text x="108" y="293" text-anchor="middle" font-size="13" fill="#3C3489">how triples are stored</text>
<rect x="228" y="232" width="192" height="70" rx="9" fill="#534AB7" stroke="#534AB7"/><text x="324" y="254" text-anchor="middle" font-size="12" font-weight="600" fill="#EEEDFE">3.6</text><text x="324" y="276" text-anchor="middle" font-size="15" font-weight="600" fill="#fff">More than querying</text><text x="324" y="293" text-anchor="middle" font-size="13" fill="#EEEDFE">other uses of SPARQL</text>
<path d="M206 267 H224" stroke="#534AB7" stroke-width="1.5" marker-end="url(#m30)"/>
<rect x="444" y="232" width="192" height="70" rx="9" fill="#F1EFE8"/><text x="540" y="262" text-anchor="middle" font-size="13" fill="#5F5E5A">Every example queries</text><text x="540" y="281" text-anchor="middle" font-size="13" font-weight="600" fill="#444441">DBpedia or Wikidata</text>
</svg>
</div>

## Key points
- Lecture 3 is about **SPARQL**, the query language for RDF and RDFS
- All examples query two real knowledge graphs: **DBpedia** and **Wikidata**
- Queries grow step by step: simple, complex, then subqueries and property paths
- **3.5** answers a different question: how is RDF actually stored?
- **3.6**: SPARQL can do more than query

## From the lecture
- The order follows the slides: the two excursions come right after 3.1, because every later query uses DBpedia or Wikidata, so you need to know them first
- After 3.1–3.4 "you know all about SPARQL", but not yet how the data is stored: that is 3.5, RDF databases
- 3.6 shows that SPARQL has other purposes besides plain querying

## Sources
Knowledge Graphs (openHPI 2020), Lecture 3.0 Overview (slides and video; the video shows the same slides), Prof. Harald Sack and Dr. Mehwish Alam
