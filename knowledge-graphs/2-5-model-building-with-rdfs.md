---
layout: note
title: "2.5 Model building with RDFS"
area: knowledge-graphs
section: "Lecture 2 · Basic semantic technologies"
order: 5
seq: 25
summary: "RDF Schema (RDFS) is a vocabulary for describing your own data: classes and instances (rdfs:Class, rdf:type), properties with a domain and range, hierarchies (rdfs:subClassOf, rdfs:subPropertyOf), and labels and comments for people."
reviewed: 2026-12-17
---

<div class="figure" markdown="0">
<svg viewBox="0 0 640 404" role="img" aria-label="Schema layer above, data layer below. Greenhouse_gas is a subclass of Air_pollutant; Physicist and Chemist are subclasses of Scientist, a subclass of Person; discoverer has domain owl:Thing and range Person. Carbon_dioxide is a Greenhouse_gas and has two discoverers: van Helmont, a Physicist, and Joseph Black, a Chemist." style="width:100%;max-width:640px;font-family:Inter,system-ui,sans-serif">
<defs><marker id="mS5" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0 0L10 5L0 10z" fill="#378ADD"/></marker><marker id="mT5" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0 0L10 5L0 10z" fill="#A32D2D"/></marker><marker id="mP5" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0 0L10 5L0 10z" fill="#534AB7"/></marker></defs>
<rect x="4" y="6" width="632" height="190" rx="10" fill="none" stroke="#B4B2A9" stroke-dasharray="5 4"/>
<text x="16" y="26" font-size="11" font-weight="700" letter-spacing="0.06em" fill="#888780">SCHEMA (RDFS) · what kinds of things exist</text>
<rect x="4" y="206" width="632" height="170" rx="10" fill="none" stroke="#B4B2A9" stroke-dasharray="5 4"/>
<text x="16" y="366" font-size="11" font-weight="700" letter-spacing="0.06em" fill="#888780">DATA (RDF) · the actual things</text>
<path d="M90 140 V70" stroke="#378ADD" stroke-width="1.5" marker-end="url(#mS5)"/>
<path d="M530 96 V70" stroke="#378ADD" stroke-width="1.5" marker-end="url(#mS5)"/>
<path d="M462 150 L510 126" stroke="#378ADD" stroke-width="1.5" marker-end="url(#mS5)"/>
<path d="M580 150 L552 126" stroke="#378ADD" stroke-width="1.5" marker-end="url(#mS5)"/>
<path d="M265 140 V70" stroke="#534AB7" stroke-width="1.5" marker-end="url(#mP5)"/><text x="273" y="108" font-size="11" font-family="ui-monospace,SFMono-Regular,Menlo,monospace" fill="#3C3489">rdfs:domain</text>
<path d="M330 154 H400 V54 H468" fill="none" stroke="#534AB7" stroke-width="1.5" marker-end="url(#mP5)"/><text x="436" y="46" text-anchor="middle" font-size="11" font-family="ui-monospace,SFMono-Regular,Menlo,monospace" fill="#3C3489">rdfs:range</text>
<rect x="20" y="40" width="140" height="28" rx="4" fill="#F1EFE8" stroke="#B4B2A9"/><text x="90" y="59" text-anchor="middle" font-size="12" font-family="ui-monospace,SFMono-Regular,Menlo,monospace" fill="#444441">:Air_pollutant</text>
<rect x="20" y="140" width="140" height="28" rx="4" fill="#F1EFE8" stroke="#B4B2A9"/><text x="90" y="159" text-anchor="middle" font-size="12" font-family="ui-monospace,SFMono-Regular,Menlo,monospace" fill="#444441">:Greenhouse_gas</text>
<rect x="210" y="40" width="110" height="28" rx="4" fill="#F1EFE8" stroke="#B4B2A9"/><text x="265" y="59" text-anchor="middle" font-size="12" font-family="ui-monospace,SFMono-Regular,Menlo,monospace" fill="#444441">owl:Thing</text>
<rect x="200" y="140" width="130" height="28" rx="8" fill="#EEEDFE" stroke="#7F77DD"/><text x="265" y="159" text-anchor="middle" font-size="12" font-weight="600" font-family="ui-monospace,SFMono-Regular,Menlo,monospace" fill="#3C3489">:discoverer</text>
<rect x="470" y="40" width="120" height="28" rx="4" fill="#F1EFE8" stroke="#B4B2A9"/><text x="530" y="59" text-anchor="middle" font-size="12" font-family="ui-monospace,SFMono-Regular,Menlo,monospace" fill="#444441">:Person</text>
<rect x="470" y="96" width="120" height="28" rx="4" fill="#F1EFE8" stroke="#B4B2A9"/><text x="530" y="115" text-anchor="middle" font-size="12" font-family="ui-monospace,SFMono-Regular,Menlo,monospace" fill="#444441">:Scientist</text>
<rect x="410" y="150" width="105" height="28" rx="4" fill="#F1EFE8" stroke="#B4B2A9"/><text x="462" y="169" text-anchor="middle" font-size="12" font-family="ui-monospace,SFMono-Regular,Menlo,monospace" fill="#444441">:Physicist</text>
<rect x="530" y="150" width="100" height="28" rx="4" fill="#F1EFE8" stroke="#B4B2A9"/><text x="580" y="169" text-anchor="middle" font-size="12" font-family="ui-monospace,SFMono-Regular,Menlo,monospace" fill="#444441">:Chemist</text>
<path d="M90 280 V170" stroke="#A32D2D" stroke-width="1.5" stroke-dasharray="4 3" marker-end="url(#mT5)"/><text x="98" y="252" font-size="11" font-family="ui-monospace,SFMono-Regular,Menlo,monospace" fill="#A32D2D">rdf:type</text>
<path d="M440 246 V180" stroke="#A32D2D" stroke-width="1.5" stroke-dasharray="4 3" marker-end="url(#mT5)"/>
<path d="M580 316 V180" stroke="#A32D2D" stroke-width="1.5" stroke-dasharray="4 3" marker-end="url(#mT5)"/>
<path d="M160 290 L298 262" stroke="#534AB7" stroke-width="1.5" marker-end="url(#mP5)"/><text x="222" y="262" text-anchor="middle" font-size="11" font-family="ui-monospace,SFMono-Regular,Menlo,monospace" fill="#3C3489">:discoverer</text>
<path d="M160 300 L498 330" stroke="#534AB7" stroke-width="1.5" marker-end="url(#mP5)"/><text x="330" y="332" text-anchor="middle" font-size="11" font-family="ui-monospace,SFMono-Regular,Menlo,monospace" fill="#3C3489">:discoverer</text>
<rect x="20" y="280" width="140" height="28" rx="8" fill="#E6F1FB" stroke="#378ADD"/><text x="90" y="299" text-anchor="middle" font-size="12" font-weight="600" font-family="ui-monospace,SFMono-Regular,Menlo,monospace" fill="#0C447C">:Carbon_dioxide</text>
<rect x="300" y="246" width="200" height="28" rx="8" fill="#E6F1FB" stroke="#378ADD"/><text x="400" y="265" text-anchor="middle" font-size="12" font-family="ui-monospace,SFMono-Regular,Menlo,monospace" fill="#0C447C">:Jan_Baptist_van_Helmont</text>
<rect x="500" y="316" width="130" height="28" rx="8" fill="#E6F1FB" stroke="#378ADD"/><text x="565" y="335" text-anchor="middle" font-size="12" font-family="ui-monospace,SFMono-Regular,Menlo,monospace" fill="#0C447C">:Joseph_Black</text>
<text x="630" y="364" text-anchor="end" font-size="11" font-family="ui-monospace,SFMono-Regular,Menlo,monospace" fill="#5F5E5A">rdfs:label "Joseph Black"@en</text>
<path d="M20 394 H50" stroke="#378ADD" stroke-width="1.5" marker-end="url(#mS5)"/><text x="56" y="398" font-size="12" fill="#5F5E5A">rdfs:subClassOf (⊆)</text>
<path d="M210 394 H240" stroke="#A32D2D" stroke-width="1.5" stroke-dasharray="4 3" marker-end="url(#mT5)"/><text x="246" y="398" font-size="12" fill="#5F5E5A">rdf:type, instance of (∈)</text>
<path d="M420 394 H450" stroke="#534AB7" stroke-width="1.5" marker-end="url(#mP5)"/><text x="456" y="398" font-size="12" fill="#5F5E5A">property</text>
</svg>
</div>

The figure is the lecture's final example (slide 13). Its Turtle, with two slide typos fixed (see "Watch out"):

```turtle
@prefix rdf:  <http://www.w3.org/1999/02/22-rdf-syntax-ns#> .
@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .
@prefix owl:  <http://www.w3.org/2002/07/owl#> .
@prefix :     <http://example.org/Climate#> .

# 1. Class definitions
:Greenhouse_gas rdf:type rdfs:Class ;
    rdfs:subClassOf :Air_pollutant .
:Person     rdf:type rdfs:Class .
:Scientist  rdfs:subClassOf :Person .
:Physicist  rdfs:subClassOf :Scientist .
:Chemist    rdfs:subClassOf :Scientist .

# 2. Property definitions
:discoverer rdf:type rdf:Property ;
    rdfs:domain owl:Thing ;          # subject: any thing
    rdfs:range  :Person .            # object: a person

# 3. Instance definitions (the data)
:Carbon_dioxide rdf:type :Greenhouse_gas ;
    :discoverer :Jan_Baptist_van_Helmont , :Joseph_Black .
:Jan_Baptist_van_Helmont rdf:type :Physicist .
:Joseph_Black rdf:type :Chemist ;
    rdfs:label   "Joseph Black"@en ;
    rdfs:comment "co-discovered CO2" .
```

## Key points
- **RDFS** (RDF Schema) is a vocabulary for describing your own classes and properties
- `rdfs:Class` defines a class; `rdf:type` makes something an instance of it
- `rdf:Property` plus `rdfs:domain` and `rdfs:range`: what a property connects
- `rdfs:subClassOf` and `rdfs:subPropertyOf` build hierarchies
- `rdfs:label` and `rdfs:comment` add names and notes for humans

## Why RDFS? Where meaning comes from
- A URI is just a name. `dbr:Greenhouse_gas dbp:contributingFactorOf dbr:Greenhouse_effect` only looks meaningful because we can read English
- To a machine, it says no more than `dbr:Q141 dbp:Q144 dbr:Q142`
- So the meaning has to be written down explicitly: what kinds of things exist, and what each property connects. The lecture calls this "more semantic expressivity", and RDFS is the first step

## RDFS cheat sheet

| Term | What it says | Set view | Example |
| --- | --- | --- | --- |
| `rdfs:Class` | this is a class, a kind of thing | a set | `:Greenhouse_gas rdf:type rdfs:Class .` |
| `rdf:type` (`a`) | this is an instance of that class | x ∈ C | `:Carbon_dioxide rdf:type :Greenhouse_gas .` |
| `rdf:Property` | this is a property, a relation | a set of (subject, object) pairs | `:discoverer rdf:type rdf:Property .` |
| `rdfs:domain` | the subjects of this property are in class D | p ⊆ D × R | `:discoverer rdfs:domain :Thing .` |
| `rdfs:range` | the objects of this property are in class R | (same) | `:discoverer rdfs:range :Person .` |
| `rdfs:subClassOf` | every A is also a B | A ⊆ B | `:Greenhouse_gas rdfs:subClassOf :Air_pollutant .` |
| `rdfs:subPropertyOf` | whenever p holds, q holds too | p ⊆ q | `:sublimationTemperature rdfs:subPropertyOf :temperature .` |
| `rdfs:label` | a readable name (unlike an ID) | | `:Joseph_Black rdfs:label "Joseph Black"@en .` |
| `rdfs:comment` | a description for humans | | `:Joseph_Black rdfs:comment "co-discovered CO2" .` |
| `rdfs:seeAlso` | another resource that explains this one | | `:Joseph_Black rdfs:seeAlso <https://en.wikipedia.org/wiki/Joseph_Black> .` |
| `rdfs:isDefinedBy` | where this resource is defined (a kind of `seeAlso`) | | `:discoverer rdfs:isDefinedBy <http://example.org/Climate#> .` |

Reading the set view: *Carbon_dioxide ∈ Greenhouse_gas*, *Greenhouse_gas ⊆ Air_pollutant*, *discoverer ⊆ Thing × Person*.

## Which namespace? rdf: or rdfs:

| `rdf:` (the core) | `rdfs:` (the schema) |
| --- | --- |
| `rdf:type`, `rdf:Property`, `rdf:XMLLiteral` | `rdfs:Class`, `rdfs:Resource`, `rdfs:Literal`, `rdfs:Datatype` |
| also from 2.4: `rdf:Bag`, `rdf:first`, `rdf:Statement` … | `rdfs:domain`, `rdfs:range`, `rdfs:subClassOf`, `rdfs:subPropertyOf` |
|  | `rdfs:label`, `rdfs:comment`, `rdfs:seeAlso`, `rdfs:isDefinedBy` |

Easy to mix up: it's **`rdf:`**`type` and **`rdf:`**`Property`, but **`rdfs:`**`Class`.

## Everything is a resource
RDFS describes itself with its own terms (the "language model" on slide 11):

<div class="figure" markdown="0">
<svg viewBox="0 0 640 250" role="img" aria-label="RDFS language model: rdfs:Literal, rdfs:Class and rdf:Property are subclasses of rdfs:Resource; rdf:XMLLiteral is a subclass of rdfs:Literal; rdfs:Datatype is a subclass of rdfs:Class; rdf:type, rdfs:domain and the other RDFS properties are instances of rdf:Property" style="width:100%;max-width:640px;font-family:Inter,system-ui,sans-serif">
<defs><marker id="mS5b" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0 0L10 5L0 10z" fill="#378ADD"/></marker><marker id="mT5b" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0 0L10 5L0 10z" fill="#A32D2D"/></marker></defs>
<path d="M80 96 L178 46" stroke="#378ADD" stroke-width="1.5" marker-end="url(#mS5b)"/>
<path d="M220 96 V46" stroke="#378ADD" stroke-width="1.5" marker-end="url(#mS5b)"/>
<path d="M360 96 L262 46" stroke="#378ADD" stroke-width="1.5" marker-end="url(#mS5b)"/>
<path d="M80 170 V126" stroke="#378ADD" stroke-width="1.5" marker-end="url(#mS5b)"/>
<path d="M220 170 V126" stroke="#378ADD" stroke-width="1.5" marker-end="url(#mS5b)"/>
<path d="M460 110 H424" stroke="#A32D2D" stroke-width="1.5" stroke-dasharray="4 3" marker-end="url(#mT5b)"/><text x="442" y="103" text-anchor="middle" font-size="12" font-weight="700" font-family="ui-monospace,SFMono-Regular,Menlo,monospace" fill="#A32D2D">a</text>
<rect x="150" y="14" width="140" height="30" rx="4" fill="#F1EFE8" stroke="#888780" stroke-width="1.5"/><text x="220" y="34" text-anchor="middle" font-size="12" font-weight="700" font-family="ui-monospace,SFMono-Regular,Menlo,monospace" fill="#444441">rdfs:Resource</text>
<rect x="20" y="96" width="120" height="28" rx="4" fill="#F1EFE8" stroke="#B4B2A9"/><text x="80" y="115" text-anchor="middle" font-size="12" font-family="ui-monospace,SFMono-Regular,Menlo,monospace" fill="#444441">rdfs:Literal</text>
<rect x="160" y="96" width="120" height="28" rx="4" fill="#F1EFE8" stroke="#B4B2A9"/><text x="220" y="115" text-anchor="middle" font-size="12" font-family="ui-monospace,SFMono-Regular,Menlo,monospace" fill="#444441">rdfs:Class</text>
<rect x="300" y="96" width="120" height="28" rx="4" fill="#F1EFE8" stroke="#B4B2A9"/><text x="360" y="115" text-anchor="middle" font-size="12" font-family="ui-monospace,SFMono-Regular,Menlo,monospace" fill="#444441">rdf:Property</text>
<rect x="20" y="170" width="120" height="28" rx="4" fill="#F1EFE8" stroke="#B4B2A9"/><text x="80" y="189" text-anchor="middle" font-size="12" font-family="ui-monospace,SFMono-Regular,Menlo,monospace" fill="#444441">rdf:XMLLiteral</text>
<rect x="160" y="170" width="120" height="28" rx="4" fill="#F1EFE8" stroke="#B4B2A9"/><text x="220" y="189" text-anchor="middle" font-size="12" font-family="ui-monospace,SFMono-Regular,Menlo,monospace" fill="#444441">rdfs:Datatype</text>
<rect x="460" y="40" width="170" height="168" rx="8" fill="#EEEDFE" stroke="#7F77DD"/>
<text x="545" y="62" text-anchor="middle" font-size="12" font-weight="700" fill="#26215C">the properties</text>
<text x="478" y="86" font-size="11" font-family="ui-monospace,SFMono-Regular,Menlo,monospace" fill="#3C3489">rdf:type</text>
<text x="478" y="104" font-size="11" font-family="ui-monospace,SFMono-Regular,Menlo,monospace" fill="#3C3489">rdfs:domain</text>
<text x="478" y="122" font-size="11" font-family="ui-monospace,SFMono-Regular,Menlo,monospace" fill="#3C3489">rdfs:range</text>
<text x="478" y="140" font-size="11" font-family="ui-monospace,SFMono-Regular,Menlo,monospace" fill="#3C3489">rdfs:subClassOf</text>
<text x="478" y="158" font-size="11" font-family="ui-monospace,SFMono-Regular,Menlo,monospace" fill="#3C3489">rdfs:subPropertyOf</text>
<text x="478" y="176" font-size="11" font-family="ui-monospace,SFMono-Regular,Menlo,monospace" fill="#3C3489">rdfs:label</text>
<text x="478" y="194" font-size="11" font-family="ui-monospace,SFMono-Regular,Menlo,monospace" fill="#3C3489">rdfs:comment …</text>
<path d="M20 236 H50" stroke="#378ADD" stroke-width="1.5" marker-end="url(#mS5b)"/><text x="56" y="240" font-size="12" fill="#5F5E5A">rdfs:subClassOf</text>
<path d="M190 236 H220" stroke="#A32D2D" stroke-width="1.5" stroke-dasharray="4 3" marker-end="url(#mT5b)"/><text x="226" y="240" font-size="12" fill="#5F5E5A">rdf:type (a)</text>
</svg>
</div>

- `rdfs:Resource` is the top: **everything** in RDF is a resource
- Classes, properties, literals and datatypes are all special kinds of resource
- `rdfs:Datatype` is a kind of class; `rdf:XMLLiteral` is a kind of literal
- All the RDFS properties are themselves instances of `rdf:Property`
- Even `rdfs:Class` is a class: `rdfs:Class rdf:type rdfs:Class`

All of these facts were checked against an RDFS reasoner's built-in axioms.

## What this buys you (preview of 2.6)
From the example's 16 triples, an RDFS reasoner derives facts nobody wrote down:
- `:Joseph_Black` is a `:Scientist` and a `:Person` (Chemist ⊆ Scientist ⊆ Person)
- `:Jan_Baptist_van_Helmont` is a `:Person`
- `:Carbon_dioxide` is an `:Air_pollutant` (Greenhouse_gas ⊆ Air_pollutant)

Checked with an RDFS reasoner: 16 triples grow to 61. The rules behind this come in 2.6.

## Watch out
- **Domain and range don't check your data.** They are rules for drawing conclusions, not validation. Point `:discoverer` at a typo, and RDFS concludes the typo is a `:Person` ★
- **The set view is a subset:** discoverer ⊆ Thing × Person. It is not the whole Cartesian product, as the audio puts it
- **Slide 13, two typos:** `@prefix owl: <…>` lacks its final `.`, and `rdfs:domain owl:Thing .` needs `;` because `rdfs:range` follows. A parser rejects the slide as printed (checked); the code above is fixed
- **Slide 8** writes `rdfs:XMLLiteral`; it's `rdf:XMLLiteral`, as slide 11 shows
- **`owl:Thing`** comes from OWL (next lectures). In plain RDFS the top class is `rdfs:Resource`, and slide 7 uses its own `:Thing`
- **Slide 13** types van Helmont as `:Physicist`; he's usually described as a chemist and physician

> **My view:** Four terms do most of the work in RDFS: `rdf:type`, `rdfs:subClassOf`, `rdfs:domain` and `rdfs:range`. Learn those with their set view (∈, ⊆, ×) and the rest is labels.

## From the lecture
- RDFS is officially the "RDF Vocabulary Description Language"
- With IDs like Q141 or Q142 you can't even read the name, so the meaning must be defined explicitly
- Set view throughout: an instance is an element (∈), a subclass is a subset (⊆), a property relates two sets (×)
- A schema file has three parts: class definitions, property definitions, instance definitions
- Next, 2.6: logical inference with RDF(S), drawing new facts from these definitions

## Sources
Knowledge Graphs (openHPI 2020), Lecture 2.5 (slides and video), Prof. Harald Sack and Dr. Mehwish Alam · [RDF Schema 1.1](https://www.w3.org/TR/rdf-schema/), W3C · [RDF 1.1 Semantics](https://www.w3.org/TR/rdf11-mt/) (RDFS entailment), W3C
