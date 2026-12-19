---
layout: note
title: "4.1 A brief history of ontologies"
area: knowledge-graphs
section: "Lecture 4 · Knowledge representation with ontologies"
order: 1
seq: 41
summary: "Ontology began as philosophy's study of being. In computer science, an ontology is an explicit, formal specification of a shared conceptualization: classes, relations, constraints and instances that machines can reason with."
reviewed: 2026-12-19
---

<div class="figure" markdown="0">
<svg viewBox="0 0 640 206" role="img" aria-label="The definition an ontology is an explicit, formal specification of a shared conceptualization, with each key word explained: explicit means every concept is defined, formal means machine-understandable, shared means agreed by consensus, conceptualization means an abstract model of a domain." style="width:100%;max-width:640px;font-family:Inter,system-ui,sans-serif">
<rect x="8" y="8" width="624" height="58" rx="8" fill="#F1EFE8"/>
<text x="320" y="43" text-anchor="middle" font-size="17" fill="#26215C">An ontology is an <tspan font-weight="700" fill="#534AB7">explicit</tspan>, <tspan font-weight="700" fill="#A32D2D">formal</tspan> specification of a <tspan font-weight="700" fill="#0F6E56">shared</tspan> <tspan font-weight="700" fill="#0C447C">conceptualization</tspan>.</text>
<rect x="8" y="82" width="148" height="112" rx="8" fill="#EEEDFE" stroke="#7F77DD"/><rect x="166" y="82" width="148" height="112" rx="8" fill="#FCEBEB" stroke="#A32D2D"/><rect x="324" y="82" width="148" height="112" rx="8" fill="#E1F5EE" stroke="#0F6E56"/><rect x="482" y="82" width="150" height="112" rx="8" fill="#E6F1FB" stroke="#378ADD"/>
<g text-anchor="middle" font-size="14" font-weight="700"><text x="82" y="106" fill="#534AB7">explicit</text><text x="240" y="106" fill="#A32D2D">formal</text><text x="398" y="106" fill="#0F6E56">shared</text><text x="557" y="106" fill="#0C447C">conceptualization</text></g>
<g text-anchor="middle" font-size="12" fill="#444441">
<text x="82" y="132">the meaning of every</text><text x="82" y="149">concept is defined;</text><text x="82" y="166">nothing is left implicit</text>
<text x="240" y="132">machine-understandable,</text><text x="240" y="149">so based on</text><text x="240" y="166">mathematical logic</text>
<text x="398" y="132">a consensus: everyone</text><text x="398" y="149">who uses it agrees</text><text x="398" y="166">on what it means</text>
<text x="557" y="132">an abstract model of</text><text x="557" y="149">a domain: its relevant</text><text x="557" y="166">concepts and relations</text>
</g>
</svg>
</div>

Slide 8, word by word. The sentence is usually credited to Gruber (1993); see "Watch out".

## Key points
- In philosophy, **Ontology** is the study of being and its basic categories
- In computer science, **an ontology** models one domain formally, so machines can reason
- Building blocks: **classes, attributes, relations, constraints, axioms, instances**
- Knowledge about classes is **terminological**; about instances, **assertional**
- Together they form a **knowledge base**; knowledge graphs lean to the instance side

## Why ontologies: recap
To share knowledge, people and machines need a common language ([1.1](1-1-data-information-knowledge.html)). Each layer adds something, and only the last adds rules:

| Layer | Adds | Example from these notes |
| --- | --- | --- |
| Syntax | common symbols | the URI `dbo:Book` |
| Semantics | agreed meaning | everyone means the same thing by it |
| Taxonomy | classification | Greenhouse gas ⊆ Air pollutant |
| Thesaurus | associations between concepts | `skos:broader` between Wikipedia categories ([Excursion 2](3-e2-excursion-2-dbpedia.html)) |
| Ontology | rules: which relations are allowed and make sense | Car ∩ Volcanic eruption = ∅ |

Knowledge itself sits where truths and beliefs overlap: "a subset of all true beliefs" (slide 4).

## From philosophy to computer science

| | Philosophy | Computer science |
| --- | --- | --- |
| The word | **Ontology**, singular: "the study of the nature of being, existence or reality, and the basic categories of being and their relations" | **an ontology**, countable: one per domain |
| Key names | Plato (428–348 BCE), Aristotle (384–322 BCE) | Thomas R. Gruber (1993) |
| What it produces | categories of everything that exists | classes, relations and rules a machine can use |

Aristotle sorted everything that exists into ten categories, an early **upper ontology**: substance, quantity, quality, relation, place, time, position, state, action and affection ★.

## Building blocks
Slides 9–13, with what they become in RDF ★ (OWL comes in 4.3):

| Block | What it is | Lecture example | In RDF(S) / OWL ★ |
| --- | --- | --- | --- |
| Class | a set of objects, i.e. a concept | Greenhouse Gas | `rdfs:Class`, `owl:Class` |
| Attribute | a name–value pair | chemical formula `<string>`, mass `<float>` | a property whose object is a literal |
| Relation | an attribute whose value is another object | Air Pollution *has cause* Car | a property whose object is a resource |
| Constraint | which values are allowed: cardinality, disjointness | Car ∩ Volcanic Eruption = ∅; n : 1 | not in RDFS (4.2); OWL can |
| Axiom | knowledge the other blocks can't express | "It is not possible to disprove climate change" | a logical statement |
| Instance | one individual of a class | Carbon Dioxide | `rdf:type` |

Attributes and relations are both the predicate (= property) of a triple. The difference is the object: an attribute's object is a value (`"CO2"`), a relation's object is another thing (`:Car`).

The same climate example moves from informal to formal (slide 9):
- **Informal:** "Carbon dioxide is a colorless gas with a density about 60% higher than that of dry air…"
- **Semi-formal:** Carbon dioxide: name `<string>`, chemical formula `<string>`, mass `<float>`, density `<float>`…
- **Formal:** classes, relations and constraints, as in the figure below

## Terminological vs assertional knowledge

<div class="figure" markdown="0">
<svg viewBox="0 0 640 272" role="img" aria-label="Slide 13 as a graph. Left, terminological knowledge about classes: GreenhouseGas is rdfs:subClassOf AirPollutant, and GreenhouseGas isSubjectOf ScientificArticle. Right, assertional knowledge about one instance: CarbonDioxide hasName Carbon Dioxide and hasChemicalFormula CO2. An rdf:type arrow links CarbonDioxide to GreenhouseGas. Together they form a knowledge base." style="width:100%;max-width:640px;font-family:Inter,system-ui,sans-serif">
<defs><marker id="m41b" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0 0L10 5L0 10z" fill="#378ADD"/></marker><marker id="m41p" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0 0L10 5L0 10z" fill="#534AB7"/></marker></defs>
<rect x="8" y="8" width="306" height="220" rx="8" fill="#E6F1FB"/><rect x="326" y="8" width="306" height="220" rx="8" fill="#EEEDFE"/>
<text x="20" y="28" font-size="12.5" font-weight="700" fill="#0C447C">Terminological knowledge</text><text x="20" y="44" font-size="11" fill="#5F5E5A">classes and their relations (TBox ★)</text>
<text x="338" y="28" font-size="12.5" font-weight="700" fill="#3C3489">Assertional knowledge</text><text x="338" y="44" font-size="11" fill="#5F5E5A">instances and their facts (ABox ★)</text>
<g font-size="12" font-family="ui-monospace,SFMono-Regular,Menlo,monospace" text-anchor="middle">
<rect x="93" y="60" width="140" height="28" rx="6" fill="#fff" stroke="#378ADD"/><text x="163" y="79" fill="#0C447C">:AirPollutant</text>
<rect x="93" y="122" width="140" height="28" rx="6" fill="#fff" stroke="#378ADD"/><text x="163" y="141" fill="#0C447C">:GreenhouseGas</text>
<rect x="73" y="184" width="180" height="28" rx="6" fill="#fff" stroke="#378ADD"/><text x="163" y="203" fill="#0C447C">:ScientificArticle</text>
<rect x="404" y="60" width="146" height="28" rx="6" fill="#F1EFE8" stroke="#B4B2A9"/><text x="477" y="79" fill="#444441">"Carbon Dioxide"</text>
<rect x="404" y="122" width="146" height="28" rx="6" fill="#fff" stroke="#7F77DD"/><text x="477" y="141" fill="#26215C">:CarbonDioxide</text>
<rect x="442" y="184" width="70" height="28" rx="6" fill="#F1EFE8" stroke="#B4B2A9"/><text x="477" y="203" fill="#444441">"CO2"</text>
</g>
<path d="M163 120 V92" stroke="#378ADD" stroke-width="1.5" marker-end="url(#m41b)"/><path d="M163 152 V180" stroke="#378ADD" stroke-width="1.5" marker-end="url(#m41b)"/>
<path d="M477 120 V92" stroke="#534AB7" stroke-width="1.5" marker-end="url(#m41p)"/><path d="M477 152 V180" stroke="#534AB7" stroke-width="1.5" marker-end="url(#m41p)"/>
<path d="M402 136 H237" stroke="#534AB7" stroke-width="1.8" marker-end="url(#m41p)"/>
<g font-size="11" font-family="ui-monospace,SFMono-Regular,Menlo,monospace"><text x="171" y="110" fill="#0C447C">rdfs:subClassOf</text><text x="171" y="172" fill="#0C447C">:isSubjectOf</text><text x="485" y="110" fill="#3C3489">:hasName</text><text x="485" y="172" fill="#3C3489">:hasChemicalFormula</text></g>
<text x="320" y="129" text-anchor="middle" font-size="11" font-weight="700" font-family="ui-monospace,SFMono-Regular,Menlo,monospace" fill="#3C3489">rdf:type ("is a")</text>
<rect x="8" y="238" width="624" height="28" rx="6" fill="#F1EFE8"/>
<text x="320" y="257" text-anchor="middle" font-size="12.5" fill="#444441"><tspan font-weight="700">Knowledge base</tspan> = terminological + assertional knowledge</text>
</svg>
</div>

The same in Turtle:

```turtle
@prefix rdf:  <http://www.w3.org/1999/02/22-rdf-syntax-ns#> .
@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .
@prefix :     <http://example.org/climate#> .

# terminological knowledge: classes and how they relate
:GreenhouseGas rdfs:subClassOf :AirPollutant .
:isSubjectOf rdfs:domain :GreenhouseGas ;
             rdfs:range  :ScientificArticle .

# assertional knowledge: one instance and its facts
:CarbonDioxide rdf:type :GreenhouseGas ;
    :hasName "Carbon Dioxide" ;
    :hasChemicalFormula "CO2" .
```

TBox and ABox are the description-logic names for the two parts; they come back in Excursion 5 ★.

## Watch out
- **Whose definition?** Gruber (1993) wrote "an explicit specification of a conceptualization". *Formal* and *shared* were added later by Borst (1997), and Studer, Benjamins and Fensel (1998) joined the two into the sentence on slide 8 ★. Crediting it all to Gruber is common, but not his exact words
- **Disjoint, not disjunctive:** the audio calls Car and Volcanic Eruption "disjunctive". Classes with no common members are **disjoint** (Car ∩ Volcanic Eruption = ∅); *disjunction* means "or"
- **Slide 11's "1 : 1"** sits on Smog's *is subClass of* link. Cardinality belongs on relations such as *has cause*; read that label as a sketch
- **Knowledge ≠ true belief:** slide 4's "subset of all true beliefs" is the short version; philosophy adds *justified* ([1.1](1-1-data-information-knowledge.html))

> **My view:** An ontology is RDFS plus rules about what is allowed. Classes, relations and instances you already know from [2.5](2-5-model-building-with-rdfs.html); the constraints are new, and they need logic (4.2).

## From the lecture
- In the beginning there were no ontologies, plural: only Ontology, a branch of metaphysics
- "Formal" means a machine can interpret it correctly, and what machines interpret correctly is mostly logic. Logic is what makes inferences and deductions valid
- If two people understand an ontology differently, they can't communicate: consensus is essential
- Axioms are the base for new deductions, combined with the rest of the knowledge
- Knowledge graphs sit more on the instance side, but bound to an ontology they gain much more semantic strength
- Next: 4.2, why we need logic

## Sources
Knowledge Graphs (openHPI 2020), Lecture 4.1 (slides and audio), Prof. Harald Sack and Dr. Mehwish Alam · T. R. Gruber, "A Translation Approach to Portable Ontology Specifications", *Knowledge Acquisition* 5(2):199–220, 1993 · R. Studer, V. R. Benjamins, D. Fensel, "Knowledge Engineering: Principles and Methods", *Data & Knowledge Engineering* 25(1–2):161–197, 1998
