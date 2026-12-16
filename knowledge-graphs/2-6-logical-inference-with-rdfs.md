---
layout: note
title: "2.6 Logical inference with RDF(S)"
area: knowledge-graphs
section: "Lecture 2 · Basic semantic technologies"
order: 6
seq: 26
summary: "RDF(S) has formal, set-based semantics, so a machine can infer facts that were never written down. Four rules carry most of it: subClassOf, domain, range and subPropertyOf."
reviewed: 2026-12-17
---

<div class="figure" markdown="0">
<svg viewBox="0 0 640 392" role="img" aria-label="Four RDFS inference rules. 1: Fourier is a Physicist and Physicist is a subclass of Scientist, so Fourier is a Scientist. 2: Greenhouse_Effect is discoveredBy something and the domain of discoveredBy is Thing, so Greenhouse_Effect is a Thing. 3: the range of discoveredBy is Person, so the unknown discoverer is a Person. 4: discoveredBy is a subproperty of perceivedBy, so Greenhouse_Effect is perceivedBy Fourier." style="width:100%;max-width:640px;font-family:Inter,system-ui,sans-serif">
<defs><marker id="mG6" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0 0L10 5L0 10z" fill="#888780"/></marker><marker id="mR6" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0 0L10 5L0 10z" fill="#A32D2D"/></marker></defs>
<g transform="translate(6,6)">
<rect x="0" y="0" width="310" height="172" rx="10" fill="none" stroke="#B4B2A9"/>
<text x="12" y="22" font-size="13" font-weight="700" fill="#26215C">1 · subClassOf → type</text>
<rect x="8" y="39" width="124" height="26" rx="8" fill="#E6F1FB" stroke="#378ADD"/><text x="70" y="56" text-anchor="middle" font-size="11" font-family="ui-monospace,SFMono-Regular,Menlo,monospace" fill="#0C447C">Joseph_Fourier</text>
<path d="M132 52 H194" stroke="#888780" stroke-width="1.5" marker-end="url(#mG6)"/><text x="163" y="46" text-anchor="middle" font-size="10" font-family="ui-monospace,SFMono-Regular,Menlo,monospace" fill="#5F5E5A">rdf:type</text>
<rect x="196" y="39" width="106" height="26" rx="4" fill="#F1EFE8" stroke="#B4B2A9"/><text x="249" y="56" text-anchor="middle" font-size="11" font-family="ui-monospace,SFMono-Regular,Menlo,monospace" fill="#444441">Physicist</text>
<rect x="196" y="99" width="106" height="26" rx="4" fill="#F1EFE8" stroke="#B4B2A9"/><text x="249" y="116" text-anchor="middle" font-size="11" font-family="ui-monospace,SFMono-Regular,Menlo,monospace" fill="#444441">Scientist</text>
<path d="M70 65 V112 H194" fill="none" stroke="#A32D2D" stroke-width="1.5" stroke-dasharray="4 3" marker-end="url(#mR6)"/><text x="132" y="106" text-anchor="middle" font-size="10" font-family="ui-monospace,SFMono-Regular,Menlo,monospace" fill="#A32D2D">rdf:type</text>
<text x="12" y="156" font-size="10" font-family="ui-monospace,SFMono-Regular,Menlo,monospace" fill="#5F5E5A">+ Physicist rdfs:subClassOf Scientist</text>
</g>
<g transform="translate(324,6)">
<rect x="0" y="0" width="310" height="172" rx="10" fill="none" stroke="#B4B2A9"/>
<text x="12" y="22" font-size="13" font-weight="700" fill="#26215C">2 · domain → type of the subject</text>
<rect x="8" y="39" width="124" height="26" rx="8" fill="#E6F1FB" stroke="#378ADD"/><text x="70" y="56" text-anchor="middle" font-size="11" font-family="ui-monospace,SFMono-Regular,Menlo,monospace" fill="#0C447C">Greenhouse_Effect</text>
<path d="M132 52 H235" stroke="#888780" stroke-width="1.5" marker-end="url(#mG6)"/><text x="183" y="46" text-anchor="middle" font-size="10" font-family="ui-monospace,SFMono-Regular,Menlo,monospace" fill="#5F5E5A">discoveredBy</text>
<circle cx="249" cy="52" r="12" fill="#FCEBEB" stroke="#A32D2D" stroke-dasharray="3 2"/><text x="249" y="56" text-anchor="middle" font-size="10" font-family="ui-monospace,SFMono-Regular,Menlo,monospace" fill="#A32D2D">[ ]</text>
<rect x="8" y="99" width="124" height="26" rx="4" fill="#F1EFE8" stroke="#B4B2A9"/><text x="70" y="116" text-anchor="middle" font-size="11" font-family="ui-monospace,SFMono-Regular,Menlo,monospace" fill="#444441">Thing</text>
<path d="M70 65 V97" stroke="#A32D2D" stroke-width="1.5" stroke-dasharray="4 3" marker-end="url(#mR6)"/><text x="78" y="85" font-size="10" font-family="ui-monospace,SFMono-Regular,Menlo,monospace" fill="#A32D2D">rdf:type</text>
<text x="12" y="156" font-size="10" font-family="ui-monospace,SFMono-Regular,Menlo,monospace" fill="#5F5E5A">+ discoveredBy rdfs:domain Thing</text>
</g>
<g transform="translate(6,190)">
<rect x="0" y="0" width="310" height="172" rx="10" fill="none" stroke="#B4B2A9"/>
<text x="12" y="22" font-size="13" font-weight="700" fill="#26215C">3 · range → type of the object</text>
<rect x="8" y="39" width="124" height="26" rx="8" fill="#E6F1FB" stroke="#378ADD"/><text x="70" y="56" text-anchor="middle" font-size="11" font-family="ui-monospace,SFMono-Regular,Menlo,monospace" fill="#0C447C">Greenhouse_Effect</text>
<path d="M132 52 H235" stroke="#888780" stroke-width="1.5" marker-end="url(#mG6)"/><text x="183" y="46" text-anchor="middle" font-size="10" font-family="ui-monospace,SFMono-Regular,Menlo,monospace" fill="#5F5E5A">discoveredBy</text>
<circle cx="249" cy="52" r="12" fill="#FCEBEB" stroke="#A32D2D" stroke-dasharray="3 2"/><text x="249" y="56" text-anchor="middle" font-size="10" font-family="ui-monospace,SFMono-Regular,Menlo,monospace" fill="#A32D2D">[ ]</text>
<rect x="196" y="99" width="106" height="26" rx="4" fill="#F1EFE8" stroke="#B4B2A9"/><text x="249" y="116" text-anchor="middle" font-size="11" font-family="ui-monospace,SFMono-Regular,Menlo,monospace" fill="#444441">Person</text>
<path d="M249 64 V97" stroke="#A32D2D" stroke-width="1.5" stroke-dasharray="4 3" marker-end="url(#mR6)"/><text x="257" y="85" font-size="10" font-family="ui-monospace,SFMono-Regular,Menlo,monospace" fill="#A32D2D">rdf:type</text>
<text x="12" y="156" font-size="10" font-family="ui-monospace,SFMono-Regular,Menlo,monospace" fill="#5F5E5A">+ discoveredBy rdfs:range Person</text>
</g>
<g transform="translate(324,190)">
<rect x="0" y="0" width="310" height="172" rx="10" fill="none" stroke="#B4B2A9"/>
<text x="12" y="22" font-size="13" font-weight="700" fill="#26215C">4 · subPropertyOf → new triple</text>
<rect x="8" y="39" width="124" height="26" rx="8" fill="#E6F1FB" stroke="#378ADD"/><text x="70" y="56" text-anchor="middle" font-size="11" font-family="ui-monospace,SFMono-Regular,Menlo,monospace" fill="#0C447C">Greenhouse_Effect</text>
<path d="M132 52 H194" stroke="#888780" stroke-width="1.5" marker-end="url(#mG6)"/><text x="163" y="35" text-anchor="middle" font-size="10" font-family="ui-monospace,SFMono-Regular,Menlo,monospace" fill="#5F5E5A">discoveredBy</text>
<rect x="196" y="39" width="106" height="26" rx="8" fill="#E6F1FB" stroke="#378ADD"/><text x="249" y="56" text-anchor="middle" font-size="11" font-family="ui-monospace,SFMono-Regular,Menlo,monospace" fill="#0C447C">Joseph_Fourier</text>
<path d="M70 65 V112 H249 V67" fill="none" stroke="#A32D2D" stroke-width="1.5" stroke-dasharray="4 3" marker-end="url(#mR6)"/><text x="160" y="126" text-anchor="middle" font-size="10" font-family="ui-monospace,SFMono-Regular,Menlo,monospace" fill="#A32D2D">perceivedBy</text>
<text x="12" y="156" font-size="10" font-family="ui-monospace,SFMono-Regular,Menlo,monospace" fill="#5F5E5A">+ discoveredBy rdfs:subPropertyOf perceivedBy</text>
</g>
<path d="M20 380 H50" stroke="#888780" stroke-width="1.5" marker-end="url(#mG6)"/><text x="56" y="384" font-size="12" fill="#5F5E5A">given</text>
<path d="M110 380 H140" stroke="#A32D2D" stroke-width="1.5" stroke-dasharray="4 3" marker-end="url(#mR6)"/><text x="146" y="384" font-size="12" fill="#5F5E5A">inferred by RDFS</text>
<text x="290" y="384" font-size="12" fill="#5F5E5A"><tspan font-family="ui-monospace,SFMono-Regular,Menlo,monospace">+</tspan> the schema fact the rule uses</text>
</svg>
</div>

The lecture's four rules, one per box (prefixes dropped). `[ ]` is a blank node: someone discovered it, but we don't know who.

## Key points
- RDF(S) has **formal (model-theoretic) semantics**: triples describe sets and memberships
- So a machine can draw **valid, sound inferences**: new facts that must hold
- Instance = element (∈), subclass = subset (⊆), subproperty = subset of pairs (⊆)
- Four rules do the work: **subClassOf, domain, range, subPropertyOf**
- Inferred triples were never written down, yet they follow from the data

## Formal semantics: triples as sets
This is the line between RDF(S) and other data definition languages: its meaning is defined mathematically, not just by convention.

| Triple | Set view |
| --- | --- |
| `dbr:Joseph_Fourier rdf:type dbo:Physicist` | Joseph_Fourier ∈ Physicist |
| `dbo:Physicist rdfs:subClassOf dbo:Scientist` | Physicist ⊆ Scientist |
| `dbo:discoveredBy rdfs:subPropertyOf dbo:perceivedBy` | discoveredBy ⊆ perceivedBy (as sets of pairs) |

Inference is then just set logic. If x ∈ A and A ⊆ B, then x ∈ B, so Fourier ∈ Scientist. **Sound** means everything inferred is guaranteed true whenever the input is true.

## The four rules
`T(s, p, o)` means "the triple *s p o* is in the graph".

| # | Rule in words | In logic | Lecture example |
| --- | --- | --- | --- |
| 1 | an instance of a subclass is also an instance of the superclass | T(i, rdf:type, c₁) ∧ T(c₁, rdfs:subClassOf, c₂) → T(i, rdf:type, c₂) | Fourier is a Physicist, and Physicist ⊆ Scientist, ⇒ Fourier is a Scientist |
| 2 | the subject of p is in p's domain | T(i₁, p, i₂) ∧ T(p, rdfs:domain, c₁) → T(i₁, rdf:type, c₁) | Greenhouse_Effect discoveredBy … ⇒ Greenhouse_Effect is a Thing |
| 3 | the object of p is in p's range | T(i₁, p, i₂) ∧ T(p, rdfs:range, c₂) → T(i₂, rdf:type, c₂) | … discoveredBy `[ ]` ⇒ `[ ]` is a Person |
| 4 | a subproperty triple also holds for the superproperty | T(i₁, p₁, i₂) ∧ T(p₁, rdfs:subPropertyOf, p₂) → T(i₁, p₂, i₂) | discoveredBy ⊆ perceivedBy ⇒ Greenhouse_Effect perceivedBy Fourier |

Every rule is read "for all" (∀) its variables. The slides write rules 2 and 3 as one formula; here they are split, as in the W3C rules (see "Watch out").

## Try it yourself ★
The lecture example as a file, `climate.ttl`:

```turtle
@prefix rdf:  <http://www.w3.org/1999/02/22-rdf-syntax-ns#> .
@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .
@prefix dbo:  <http://dbpedia.org/ontology/> .
@prefix dbr:  <http://dbpedia.org/resource/> .

# schema
dbo:Physicist rdfs:subClassOf dbo:Scientist .
dbo:Scientist rdfs:subClassOf dbo:Person .
dbo:discoveredBy a rdf:Property ;
    rdfs:domain dbo:Thing ;
    rdfs:range  dbo:Person ;
    rdfs:subPropertyOf dbo:perceivedBy .

# data
dbr:Joseph_Fourier a dbo:Physicist .
dbr:Greenhouse_Effect dbo:discoveredBy dbr:Joseph_Fourier .
```

Run an RDFS reasoner on it (Python):

```python
# pip install rdflib owlrl
import rdflib, owlrl

g = rdflib.Graph().parse("climate.ttl")
owlrl.DeductiveClosure(owlrl.RDFS_Semantics).expand(g)
print(g.serialize(format="turtle"))
```

The 8 triples grow to 35. The ones that matter:
- `dbr:Joseph_Fourier a dbo:Scientist`: rule 1
- `dbr:Joseph_Fourier a dbo:Person`: rule 1 through the chain, and rule 3 as well
- `dbr:Greenhouse_Effect a dbo:Thing`: rule 2
- `dbr:Greenhouse_Effect dbo:perceivedBy dbr:Joseph_Fourier`: rule 4
- `dbo:Physicist rdfs:subClassOf dbo:Person`: subClassOf is transitive

All checked by running it. With an unknown discoverer, `dbo:discoveredBy []`, the blank node still becomes a `dbo:Person`.

## Watch out
- **Domain and range are separate rules.** Slides 9 and 10 write one formula that needs both. In RDFS, each works alone: rules rdfs2 and rdfs3 in the W3C spec. Checked: with only `rdfs:domain` declared, the subject still gets its type
- **"By transitivity"** (audio, rule 1): strictly, rule 1 passes a type up one level. Transitivity is the separate rule that chains A ⊆ B ⊆ C into A ⊆ C. Together they make Fourier a Person
- **URIs are case-sensitive:** slide 4 has `dbr:Greenhouse_effect`, but slides 6–12 have `dbr:Greenhouse_Effect`. To a machine, those are two different resources. DBpedia's is `Greenhouse_effect`
- **Inference adds, it never checks.** A wrong domain or range quietly produces wrong types ([2.5](2-5-model-building-with-rdfs.html))
- **Slide 4** gives the birth date as plain text, `"21 March 1768"`; as data, write `"1768-03-21"^^xsd:date` ([2.3](2-3-rdf-turtle-serialization.html))

> **My view:** RDFS inference is set logic: if x ∈ A and A ⊆ B, then x ∈ B. Learn the four rules as the four pictures above, and reasoners stop being magic.

## From the lecture
- What sets RDF(S) apart from other data definition languages is its formal semantics
- The meaning of a term in an RDF(S) ontology comes from its properties and their values (instances): slide 4
- Even an unknown discoverer, a blank node with no ID, gets a class: Person
- Next: Excursion 1, RDFa: RDF on the web

## Sources
Knowledge Graphs (openHPI 2020), Lecture 2.6 (slides and video; the video shows the same slides with no extra on-screen notes), Prof. Harald Sack and Dr. Mehwish Alam · [RDF 1.1 Semantics](https://www.w3.org/TR/rdf11-mt/) (RDFS entailment rules rdfs2, rdfs3, rdfs7, rdfs9, rdfs11), W3C · [OWL-RL for Python](https://github.com/RDFLib/OWL-RL) (the reasoner used above)
