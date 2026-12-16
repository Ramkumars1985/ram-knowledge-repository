---
layout: note
title: "2.2 How to represent simple facts with RDF"
area: knowledge-graphs
section: "Lecture 2 · Basic semantic technologies"
order: 2
seq: 22
summary: "RDF states every fact as a triple: subject, predicate (RDF calls it a property) and object. Triples that share URIs join into a graph."
reviewed: 2026-12-16
---

<div class="figure" markdown="0">
<svg viewBox="0 0 640 304" role="img" aria-label="RDF graph: the greenhouse effect, its discoverer Joseph Fourier, his birth date and birthplace Auxerre, and Auxerre's country France" style="width:100%;max-width:640px;font-family:Inter,system-ui,sans-serif">
<defs><marker id="mG" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0 0L10 5L0 10z" fill="#534AB7"/></marker></defs>
<text x="116" y="14" text-anchor="middle" font-size="12" fill="#888780">subject</text><text x="327" y="14" text-anchor="middle" font-size="12" fill="#888780">predicate <tspan fill="#3C3489" font-weight="600">= property in RDF</tspan></text><text x="510" y="14" text-anchor="middle" font-size="12" fill="#888780">object</text>
<rect x="16" y="24" width="200" height="40" rx="9" fill="#E6F1FB" stroke="#378ADD"/><text x="116" y="49" text-anchor="middle" font-size="14" font-weight="600" font-family="ui-monospace,SFMono-Regular,Menlo,monospace" fill="#0C447C">Greenhouse_effect</text>
<path d="M218 44 H436" stroke="#534AB7" stroke-width="1.5" marker-end="url(#mG)"/><text x="327" y="36" text-anchor="middle" font-size="12" font-family="ui-monospace,SFMono-Regular,Menlo,monospace" fill="#3C3489">dbo:discoveredIn</text>
<rect x="440" y="24" width="140" height="40" rx="4" fill="#F1EFE8" stroke="#B4B2A9"/><text x="510" y="49" text-anchor="middle" font-size="14" font-family="ui-monospace,SFMono-Regular,Menlo,monospace" fill="#444441">"1824"</text>
<path d="M116 66 V120" stroke="#534AB7" stroke-width="1.5" marker-end="url(#mG)"/><text x="126" y="97" font-size="12" font-family="ui-monospace,SFMono-Regular,Menlo,monospace" fill="#3C3489">dbo:discoverer</text>
<rect x="16" y="124" width="200" height="40" rx="9" fill="#E6F1FB" stroke="#378ADD"/><text x="116" y="149" text-anchor="middle" font-size="14" font-weight="600" font-family="ui-monospace,SFMono-Regular,Menlo,monospace" fill="#0C447C">Joseph_Fourier</text>
<path d="M218 144 H436" stroke="#534AB7" stroke-width="1.5" marker-end="url(#mG)"/><text x="327" y="136" text-anchor="middle" font-size="12" font-family="ui-monospace,SFMono-Regular,Menlo,monospace" fill="#3C3489">dbo:birthDate</text>
<rect x="440" y="124" width="160" height="40" rx="4" fill="#F1EFE8" stroke="#B4B2A9"/><text x="520" y="149" text-anchor="middle" font-size="14" font-family="ui-monospace,SFMono-Regular,Menlo,monospace" fill="#444441">"1768-03-21"</text>
<path d="M116 166 V220" stroke="#534AB7" stroke-width="1.5" marker-end="url(#mG)"/><text x="126" y="197" font-size="12" font-family="ui-monospace,SFMono-Regular,Menlo,monospace" fill="#3C3489">dbo:birthPlace</text>
<rect x="16" y="224" width="200" height="40" rx="9" fill="#E6F1FB" stroke="#378ADD"/><text x="116" y="249" text-anchor="middle" font-size="14" font-weight="600" font-family="ui-monospace,SFMono-Regular,Menlo,monospace" fill="#0C447C">Auxerre</text>
<path d="M218 244 H436" stroke="#534AB7" stroke-width="1.5" marker-end="url(#mG)"/><text x="327" y="236" text-anchor="middle" font-size="12" font-family="ui-monospace,SFMono-Regular,Menlo,monospace" fill="#3C3489">dbo:country</text>
<rect x="440" y="224" width="160" height="40" rx="9" fill="#E6F1FB" stroke="#378ADD"/><text x="520" y="249" text-anchor="middle" font-size="14" font-weight="600" font-family="ui-monospace,SFMono-Regular,Menlo,monospace" fill="#0C447C">France</text>
<rect x="16" y="284" width="14" height="14" rx="3" fill="#E6F1FB" stroke="#378ADD"/><text x="36" y="296" font-size="12" fill="#5F5E5A">resource, named by a URI</text>
<rect x="210" y="284" width="14" height="14" rx="2" fill="#F1EFE8" stroke="#B4B2A9"/><text x="230" y="296" font-size="12" fill="#5F5E5A">literal: a plain value</text>
<text x="630" y="296" text-anchor="end" font-size="12" fill="#888780">dbo: = dbpedia.org/ontology/</text>
</svg>
</div>

## Key points
- Every fact is a **triple**: subject, predicate (in RDF, the **property**), object
- Subject and predicate are **URIs**; the object is a URI or a **literal**
- Triples that share URIs join into one **graph**
- **Literals** can carry a datatype (`xsd:date`) or a language tag (`@en`)
- A **blank node** stands for something unnamed; nobody outside can refer to it

## One fact, written out
"The greenhouse effect was discovered in 1824" as a single line of **N-Triples**, the simplest way to write RDF:

```
<http://dbpedia.org/resource/Greenhouse_effect> <http://dbpedia.org/ontology/discoveredIn> "1824" .
```

| Subject | Predicate (= property in RDF) | Object |
| --- | --- | --- |
| `<http://dbpedia.org/resource/Greenhouse_effect>` | `<http://dbpedia.org/ontology/discoveredIn>` | `"1824"` |
| the greenhouse effect | was discovered in | 1824 |
| always a URI | always a URI | a URI or a literal |

- The middle part is the **predicate**, as in a sentence; RDF calls it a **property**, so here the two words mean the same thing
- URIs go in angle brackets `< >`; literals go in double quotes
- Every statement ends with a dot

## The parts of an RDF graph

| Part | What it is | In the example |
| --- | --- | --- |
| Individuals (entities) | things, each named by a URI | Greenhouse_effect, Joseph_Fourier, Auxerre, France |
| Classes | groups of individuals | the categories Climate change and Atmosphere |
| Properties | the predicates: relations, also named by URIs | discoverer, birthPlace, country |
| Literals | values with no existence of their own | "1824", "1768-03-21", Auxerre's latitude 47.7986 |
| Vocabularies | shared sets of terms, grouped by namespace | DBpedia ontology, Dublin Core terms, W3C geo |

The slides write `birthdate` and `birthplace`; real DBpedia uses `dbo:birthDate` and `dbo:birthPlace` (checked 16 Dec 2026). `discoveredIn` and `discoverer` are illustrative: DBpedia has no such facts about the greenhouse effect.

## Literals: datatypes and languages
**Typed literals** use XML Schema datatypes (namespace `http://www.w3.org/2001/XMLSchema#`, usually shortened to `xsd:`). **Language tags** mark the language of a piece of text.

```
"Semantics"^^<http://www.w3.org/2001/XMLSchema#string>
"1161.00"^^<http://www.w3.org/2001/XMLSchema#float>
"2015-08-02"^^<http://www.w3.org/2001/XMLSchema#date>
"Semantik"@de    "Semantics"@en
```

## Blank nodes
A blank node says *something exists* with these properties, without naming it. Its label (`_:x` below) only means something inside one file, so it can't be referenced from outside.

```
_:x <http://dbpedia.org/ontology/discoveredIn> "1824" .
_:x <http://dbpedia.org/ontology/discoverer> <http://dbpedia.org/resource/Joseph_Fourier> .
```

That reads: "something was discovered in 1824 by Joseph Fourier", without saying what.

## Ways to write RDF

| Format | What it is |
| --- | --- |
| N-Triples | one triple per line, full URIs; the simplest |
| Turtle | N-Triples plus shortcuts; **used in this course** |
| TriG | Turtle extended to several graphs |
| N-Quads | N-Triples plus a graph name, for several graphs |
| JSON-LD | RDF as JSON; also handles several graphs |
| RDF/XML | RDF as XML, what DBpedia returned in [2.1](2-1-how-to-identify-and-access-things.html) |
| RDFa | RDF inside HTML pages (the lecture 2 excursion) |

> **My view:** Triples look almost too simple, but that is the strength: every fact fits the same three slots, so data from anywhere can be merged.

## From the lecture
- The running example is the **greenhouse effect**, because climate change is "the Everest of all problems" (from [1.4](1-4-towards-universal-knowledge-representation.html))
- Drawn intuitively, a fact is a **directed graph**: two nodes and a labelled arrow
- The dates 1824 and 1768 are date literals; Auxerre's latitude and longitude are floats
- Vocabularies are **standard** sets of terms that many knowledge graphs share
- Next, 2.3 covers the Turtle serialization in detail

## Sources
Knowledge Graphs (openHPI 2020), Lecture 2.2 (slides and video), Prof. Harald Sack and Dr. Mehwish Alam · [RDF 1.1 Concepts and Abstract Syntax](https://www.w3.org/TR/rdf11-concepts/), W3C · [DBpedia: Joseph Fourier](https://dbpedia.org/page/Joseph_Fourier)
