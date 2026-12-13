---
layout: note
title: "1.5 The Semantic Web"
area: knowledge-graphs
section: "Lecture 1 · Knowledge graphs in the Web of Data"
order: 5
seq: 15
summary: "The Semantic Web is a stack of standards (URIs, RDF, RDFS and OWL, logic, SPARQL) that gives Web data explicit meaning machines can query and reason over."
reviewed: 2026-12-13
---

<div class="figure" markdown="0">
<svg viewBox="0 0 640 356" role="img" aria-label="The Semantic Web technology stack, with a Mount Everest example for each layer" style="width:100%;max-width:640px;font-family:Inter,system-ui,sans-serif">
<defs><marker id="mS" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0 0L10 5L0 10z" fill="#888780"/></marker></defs>
<text x="136" y="20" text-anchor="middle" font-size="12" fill="#888780">layer</text><text x="442" y="20" text-anchor="middle" font-size="12" fill="#888780">Mount Everest example</text>
<path d="M22 346 V38" stroke="#888780" stroke-width="1.2" marker-end="url(#mS)"/><text transform="translate(14 192) rotate(-90)" text-anchor="middle" font-size="12" fill="#888780">each layer builds on the one below</text>
<rect x="36" y="32" width="200" height="46" rx="9" fill="#E6F1FB" stroke="#378ADD"/><text x="136" y="52" text-anchor="middle" font-size="15" font-weight="600" fill="#0C447C">Applications</text><text x="136" y="70" text-anchor="middle" font-size="13" fill="#378ADD">use only the parts they need</text>
<rect x="252" y="32" width="380" height="46" rx="9" fill="#F1EFE8" stroke="#B4B2A9"/><text x="264" y="60" font-size="13" fill="#444441">Timeline: Empedocles died on Mount Etna, 430 BCE</text>
<rect x="36" y="86" width="200" height="46" rx="9" fill="#EEEDFE" stroke="#7F77DD"/><text x="136" y="106" text-anchor="middle" font-size="15" font-weight="600" fill="#26215C">SPARQL</text><text x="136" y="124" text-anchor="middle" font-size="13" fill="#3C3489">asks questions of the data</text>
<rect x="252" y="86" width="380" height="46" rx="9" fill="#F1EFE8" stroke="#B4B2A9"/><text x="264" y="114" font-size="13" font-family="ui-monospace,SFMono-Regular,Menlo,monospace" fill="#444441">?person dbo:deathPlace ?mountain</text>
<rect x="36" y="140" width="200" height="46" rx="9" fill="#EEEDFE" stroke="#7F77DD"/><text x="136" y="160" text-anchor="middle" font-size="15" font-weight="600" fill="#26215C">Logic · rules</text><text x="136" y="178" text-anchor="middle" font-size="13" fill="#3C3489">check and infer</text>
<rect x="252" y="140" width="380" height="46" rx="9" fill="#F1EFE8" stroke="#B4B2A9"/><text x="264" y="168" font-size="13" font-family="ui-monospace,SFMono-Regular,Menlo,monospace" fill="#444441">LivingPeople ∩ DeadPeople = ∅</text>
<rect x="36" y="194" width="200" height="46" rx="9" fill="#EEEDFE" stroke="#7F77DD"/><text x="136" y="214" text-anchor="middle" font-size="15" font-weight="600" fill="#26215C">RDFS · OWL</text><text x="136" y="232" text-anchor="middle" font-size="13" fill="#3C3489">define classes and properties</text>
<rect x="252" y="194" width="380" height="46" rx="9" fill="#F1EFE8" stroke="#B4B2A9"/><text x="264" y="222" font-size="13" font-family="ui-monospace,SFMono-Regular,Menlo,monospace" fill="#444441">dbo:Mountain rdfs:subClassOf dbo:Landform</text>
<rect x="36" y="248" width="200" height="46" rx="9" fill="#EEEDFE" stroke="#7F77DD"/><text x="136" y="268" text-anchor="middle" font-size="15" font-weight="600" fill="#26215C">RDF</text><text x="136" y="286" text-anchor="middle" font-size="13" fill="#3C3489">states facts as triples</text>
<rect x="252" y="248" width="380" height="46" rx="9" fill="#F1EFE8" stroke="#B4B2A9"/><text x="264" y="276" font-size="13" font-family="ui-monospace,SFMono-Regular,Menlo,monospace" fill="#444441">:Mount_Everest dbo:elevation 8848</text>
<rect x="36" y="302" width="200" height="46" rx="9" fill="#534AB7" stroke="#534AB7"/><text x="136" y="322" text-anchor="middle" font-size="15" font-weight="600" fill="#fff">URI</text><text x="136" y="340" text-anchor="middle" font-size="13" fill="#EEEDFE">gives every thing one name</text>
<rect x="252" y="302" width="380" height="46" rx="9" fill="#F1EFE8" stroke="#B4B2A9"/><text x="264" y="330" font-size="13" font-family="ui-monospace,SFMono-Regular,Menlo,monospace" fill="#444441">dbpedia.org/resource/Mount_Everest</text>
</svg>
</div>

## Key points
- The Semantic Web adds explicit, machine-readable meaning to the existing Web
- It is a **stack** of standards; each layer builds on the one below
- **URIs** name things, **RDF** states facts, **RDFS** and **OWL** define the vocabulary
- **Logic and rules** let machines check constraints and infer new facts
- **SPARQL** queries the data; Linked Data uses only a few layers

## Facts as triples
Every RDF fact has three parts: a **subject**, a **property** and an **object**. The object is either another thing (with its own URI) or a plain value such as text, a number or a date.

| Subject | Property | Object |
| --- | --- | --- |
| `:Mount_Everest` | `rdf:type` | `dbo:Mountain` (a class) |
| `:Mount_Everest` | `foaf:name` | `"Mount Everest"@en` (text) |
| `:Mount_Everest` | `dbo:elevation` | `8848` (number) |
| `:Mount_Everest` | `dbo:namedAfter` | `:George_Everest` (another thing) |
| `:George_Everest` | `dbo:birthdate` | `"1790-07-04"^^xsd:date` (date) |

The prefixes are short forms: `:` stands for `http://dbpedia.org/resource/` and `dbo:` for the DBpedia ontology.

## Vocabulary and logic

<div class="figure" markdown="0">
<svg viewBox="0 0 640 332" role="img" aria-label="Entities and classes for Mount Everest and George Everest, with a disjointness constraint and an inferred fact" style="width:100%;max-width:640px;font-family:Inter,system-ui,sans-serif">
<defs><marker id="mT" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0 0L10 5L0 10z" fill="#534AB7"/></marker><marker id="mTr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0 0L10 5L0 10z" fill="#A32D2D"/></marker></defs>
<text x="630" y="22" text-anchor="end" font-size="12" fill="#888780">entities</text>
<path d="M10 124 H630" stroke="#B4B2A9" stroke-width="1" stroke-dasharray="4 4"/>
<text x="630" y="140" text-anchor="end" font-size="12" fill="#888780">classes</text>
<rect x="20" y="40" width="170" height="40" rx="9" fill="#E6F1FB" stroke="#378ADD"/><text x="105" y="65" text-anchor="middle" font-size="15" font-weight="600" fill="#0C447C">Mount Everest</text>
<rect x="420" y="40" width="180" height="40" rx="9" fill="#E6F1FB" stroke="#378ADD"/><text x="510" y="65" text-anchor="middle" font-size="15" font-weight="600" fill="#0C447C">George Everest</text>
<path d="M192 60 H416" stroke="#534AB7" stroke-width="1.5" marker-end="url(#mT)"/><text x="304" y="52" text-anchor="middle" font-size="13" fill="#3C3489">namedAfter</text>
<rect x="20" y="150" width="170" height="40" rx="9" fill="#EEEDFE" stroke="#7F77DD"/><text x="105" y="175" text-anchor="middle" font-size="15" font-weight="600" fill="#26215C">Mountain</text>
<rect x="20" y="250" width="170" height="40" rx="9" fill="#EEEDFE" stroke="#7F77DD"/><text x="105" y="275" text-anchor="middle" font-size="15" font-weight="600" fill="#26215C">Landform</text>
<rect x="230" y="150" width="150" height="40" rx="9" fill="#EEEDFE" stroke="#7F77DD"/><text x="305" y="175" text-anchor="middle" font-size="15" font-weight="600" fill="#26215C">LivingPeople</text>
<rect x="420" y="150" width="180" height="40" rx="9" fill="#EEEDFE" stroke="#7F77DD"/><text x="510" y="175" text-anchor="middle" font-size="15" font-weight="600" fill="#26215C">DeadPeople</text>
<rect x="420" y="250" width="180" height="40" rx="9" fill="#534AB7" stroke="#534AB7"/><text x="510" y="275" text-anchor="middle" font-size="15" font-weight="600" fill="#fff">Person</text>
<path d="M105 82 V146" stroke="#534AB7" stroke-width="1.5" marker-end="url(#mT)"/><text x="114" y="110" font-size="13" fill="#3C3489">rdf:type</text>
<path d="M510 82 V146" stroke="#534AB7" stroke-width="1.5" marker-end="url(#mT)"/><text x="519" y="110" font-size="13" fill="#3C3489">rdf:type</text>
<path d="M105 192 V246" stroke="#534AB7" stroke-width="1.5" marker-end="url(#mT)"/><text x="114" y="224" font-size="13" fill="#3C3489">subClassOf</text>
<path d="M510 192 V246" stroke="#534AB7" stroke-width="1.5" marker-end="url(#mT)"/><text x="519" y="224" font-size="13" fill="#3C3489">subClassOf</text>
<path d="M382 170 H418" stroke="#A32D2D" stroke-width="2.5"/><text x="325" y="212" text-anchor="middle" font-size="12" fill="#A32D2D">disjoint: no one is in both</text>
<path d="M436 82 L318 146" stroke="#A32D2D" stroke-width="1.5" stroke-dasharray="5 4" marker-end="url(#mTr)"/><text x="372" y="104" text-anchor="end" font-size="13" fill="#A32D2D">is not a (inferred)</text>
<text x="320" y="322" text-anchor="middle" font-size="13" fill="#A32D2D">red dashed = a fact the machine works out from the constraint</text>
</svg>
</div>

- **RDF Schema (RDFS)** defines classes and how they nest: `dbo:Mountain` is a subclass of `dbo:Landform`
- It also says what a property links: `dbo:namedAfter` points to a `dbo:Person`; `dbo:elevation` takes a whole number
- **OWL** (based on description logics) adds constraints: `LivingPeople ∩ DeadPeople = ∅`, so no one is in both
- **Rules** add if-then logic: a person with a death date belongs to `DeadPeople`

## Asking questions with SPARQL
SPARQL is the query language for RDF. The lecture asks DBpedia: *which mountains have the most people who died there?*

```sparql
PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
PREFIX dbo: <http://dbpedia.org/ontology/>
SELECT DISTINCT ?mountain (COUNT(?person) AS ?cnt)
WHERE {
  ?mountain rdf:type dbo:Mountain .
  ?person dbo:deathPlace ?mountain .
}
GROUP BY ?mountain
ORDER BY DESC(?cnt)
```

*Try it at the [DBpedia SPARQL endpoint](https://dbpedia.org/sparql). The `rdf:` prefix here is corrected; the slide has a typo in it.*

## DBpedia vs Wikidata

| | DBpedia | Wikidata |
| --- | --- | --- |
| Names things with | readable names: `dbo:Mountain`, `dbo:deathPlace` | numeric IDs: `wd:Q8502` (mountain), `wdt:P20` (place of death) |
| The lecture's query | counts deaths per mountain | lists each death with its date and, where available, a picture |
| What it shows | Mount Everest has the most deaths | a timeline: Empedocles died on Mount Etna in 430 BCE |

> **My view:** The stack looks heavy, but the example shows the payoff: one short query answers a question that no single web page states.

## From the lecture
- The stack picture's message: formats (XML, Turtle, RDFa, microformats) are needed but not very important; standardized **information exchange** through RDF is key
- Every entity gets its own URI, which identifies it **unambiguously**, for example `http://dbpedia.org/resource/Mount_Everest`
- The queries look different because Wikidata is structured differently from DBpedia; both knowledge graphs return in later lectures
- **DBpedia** is a cross-domain knowledge graph: it covers many subjects, not one field
- **Linked Data** uses only a small selection of these technologies; it is the topic of lecture 1.6

## Sources
Knowledge Graphs (openHPI 2020), Lecture 1.5 (slides and video), Prof. Harald Sack and Dr. Mehwish Alam · Stack picture: Benjamin Nowack, [The Semantic Web – Not a piece of cake…](http://bnode.org/blog/2009/07/08/the-semantic-web-not-a-piece-of-cake), bnode.org, 2009 · [DBpedia SPARQL endpoint](https://dbpedia.org/sparql) · [Wikidata Query Service](https://query.wikidata.org/)
