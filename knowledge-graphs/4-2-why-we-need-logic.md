---
layout: note
title: "4.2 Why we need logic"
area: knowledge-graphs
section: "Lecture 4 · Knowledge representation with ontologies"
order: 2
seq: 42
summary: "RDF(S) can't say 'only', 'not both', 'exactly two' or 'not': it has no negation, so it never finds a contradiction. Ontologies need a formal logic with model-theoretic semantics."
reviewed: 2026-12-19
---

<div class="figure" markdown="0">
<svg viewBox="0 0 640 318" role="img" aria-label="Six things RDF Schema cannot express, each with the OWL feature that will fix it: a cow eats only vegetables (owl:allValuesFrom); dead and living people share no members (owl:disjointWith); a road user is exactly a motorist, motorcyclist, pedestrian or cyclist (owl:unionOf); every human has exactly two parents (owl:cardinality); properties that are transitive, unique or inverse (owl:TransitiveProperty, owl:FunctionalProperty, owl:inverseOf); and negation, so being both vegetarian and non-vegetarian is not a contradiction (owl:complementOf)." style="width:100%;max-width:640px;font-family:Inter,system-ui,sans-serif">

<g fill="#fff" stroke="#D3D1C7"><rect x="8" y="8" width="200" height="146" rx="8"/><rect x="220" y="8" width="200" height="146" rx="8"/><rect x="432" y="8" width="200" height="146" rx="8"/><rect x="8" y="164" width="200" height="146" rx="8"/><rect x="220" y="164" width="200" height="146" rx="8"/><rect x="432" y="164" width="200" height="146" rx="8"/></g>
<g font-size="12.5" font-weight="700" fill="#26215C"><text x="20" y="28">1 · Local ranges</text><text x="232" y="28">2 · Disjoint classes</text><text x="444" y="28">3 · Class combinations</text><text x="20" y="184">4 · Cardinality</text><text x="232" y="184">5 · Property features</text><text x="444" y="184">6 · Negation</text></g>
<g font-size="11.5" fill="#444441">
<text x="20" y="54">Animal <tspan fill="#534AB7" font-weight="700">eats</tspan> Food</text><text x="20" y="72" fill="#888780">(domain and range: global)</text>
<text x="20" y="96">Cow <tspan fill="#A32D2D" font-weight="700">eats only</tspan> Vegetables</text><text x="20" y="114">others eat only Meat</text>
<circle cx="285" cy="80" r="30" fill="#FCEBEB" stroke="#A32D2D"/><circle cx="355" cy="80" r="30" fill="#E6F1FB" stroke="#378ADD"/>
<text x="285" y="77" text-anchor="middle" font-size="10.5">Dead</text><text x="285" y="90" text-anchor="middle" font-size="10.5">People</text><text x="355" y="77" text-anchor="middle" font-size="10.5">Living</text><text x="355" y="90" text-anchor="middle" font-size="10.5">People</text>
<text x="320" y="128" text-anchor="middle">no one in both: ∩ = ∅</text>
<text x="444" y="54">Road User =</text><text x="456" y="72">Motorist ∪ Motorcyclist</text><text x="456" y="90">∪ Pedestrian ∪ Cyclist</text><text x="444" y="114" fill="#888780">and nothing else</text>
<text x="20" y="212">Human <tspan fill="#534AB7" font-weight="700">parent</tspan> Parent</text><text x="20" y="232">has <tspan fill="#A32D2D" font-weight="700">exactly 2</tspan> parents</text><text x="20" y="252" fill="#888780">("usually")</text>
<text x="232" y="210">transitive: <tspan font-style="italic">greater than</tspan></text><text x="232" y="230">unique: <tspan font-style="italic">has mother</tspan></text><text x="232" y="250">inverse: <tspan font-style="italic">parent of</tspan> ↔</text><text x="290" y="266"><tspan font-style="italic">child of</tspan></text>
<text x="444" y="210">:harald a :Vegetarian .</text><text x="444" y="228">:harald a :NonVegetarian .</text><text x="444" y="252" fill="#A32D2D" font-weight="700">RDFS: no contradiction</text>
</g>
<g font-size="10.5" font-family="ui-monospace,SFMono-Regular,Menlo,monospace" fill="#0F6E56">
<text x="20" y="142">OWL: owl:allValuesFrom</text><text x="232" y="142">OWL: owl:disjointWith</text><text x="444" y="142">OWL: owl:unionOf</text>
<text x="20" y="296">OWL: owl:cardinality</text><text x="232" y="284" font-size="9.5">OWL: TransitiveProperty,</text><text x="232" y="298" font-size="9.5">FunctionalProperty, inverseOf</text><text x="444" y="296">OWL: owl:complementOf</text>
</g>
</svg>
</div>

Slides 3–7: what RDF Schema cannot say. The green OWL terms are a preview of 4.3–4.4 ★.

## Key points
- RDF(S) can't express local ranges, disjointness, class combinations, cardinality or property features
- The root problem: **RDF(S) has no negation**, so nothing can contradict anything
- Ontologies need **formal semantics**, and that comes from mathematical logic
- **Logic** = the study of making formally correct deductions, so machines can automate them
- **Model-theoretic semantics** (Tarski) defines meaning by interpretation in a model

## What RDF(S) cannot say

| Gap (slide) | Example | Why RDFS fails | OWL fix ★ |
| --- | --- | --- | --- |
| Locality of global properties (3) | a cow eats only vegetables, other animals only meat | `rdfs:domain` and `rdfs:range` hold for the property everywhere | `owl:allValuesFrom` |
| Disjoint classes (4) | no one is both dead and alive | `rdfs:subClassOf` only says "is part of" | `owl:disjointWith` |
| Class combinations (5) | a road user is exactly a motorist, motorcyclist, pedestrian or cyclist | subclasses can't close a class | `owl:unionOf` |
| Cardinality (6) | every human has two parents | no way to count values | `owl:cardinality` |
| Transitivity (7) | if a > b and b > c, then a > c | only `rdfs:subClassOf` and `rdfs:subPropertyOf` are transitive, built in | `owl:TransitiveProperty` |
| Uniqueness (7) | a person has only one mother | no "at most one" | `owl:FunctionalProperty` |
| Inverse (7) | *parent of* is the inverse of *child of* | no link between two properties' directions | `owl:inverseOf` |
| Negation (7) | Harald is vegetarian and non-vegetarian | no "not", so no contradiction | `owl:complementOf`, `owl:disjointWith` |

## Try it yourself: RDFS misses the contradiction ★
`harald.ttl` (slide 7), plus one OWL line:

```turtle
@prefix rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#> .
@prefix owl: <http://www.w3.org/2002/07/owl#> .
@prefix :    <http://example.org/> .

:harald rdf:type :Vegetarian .
:harald rdf:type :NonVegetarian .

# OWL only: the two classes share no members
:Vegetarian owl:disjointWith :NonVegetarian .
```

```python
# pip install rdflib owlrl
import rdflib, owlrl

ERROR = rdflib.URIRef("http://www.daml.org/2002/03/agents/agent-ont#error")
for semantics in (owlrl.RDFS_Semantics, owlrl.OWLRL_Semantics):
    g = rdflib.Graph().parse("harald.ttl")
    owlrl.DeductiveClosure(semantics).expand(g)
    print(semantics.__name__, [str(m) for m in g.objects(None, ERROR)])
```

Output (checked by running it):

```text
RDFS_Semantics []
OWLRL_Semantics ['Disjoint classes http://example.org/Vegetarian and http://example.org/NonVegetarian have a common individual http://example.org/harald']
```

The RDFS reasoner happily accepts both types. Read with OWL's meaning, the same data is a contradiction.

## Logic in four definitions

| Term | Meaning (slides 9–11) | Example |
| --- | --- | --- |
| Logic | the study of how to make formally correct deductions and inferences | |
| Why *formal* | so that deduction can be automated by a program | |
| Syntax | symbols without meaning: rules for well-formed strings | `If (i<0) then display ("negative account!")` |
| Semantics | the meaning of syntax: how complex expressions get meaning from atomic ones | "print the message if the account balance is negative" |

Leibniz had the dream in 1687: make reasoning as tangible as mathematics, so a dispute is settled with *"Let us calculate"* (slide 10).

Why care about semantics? Philosophically, it ties statements to the world they describe. Practically, to build and test ontology tools, relationships such as entailment must be defined precisely: they define how the tools should behave (slides 12–13, after Bertrand Russell and Ian Horrocks).

## Three kinds of semantics
Slides 14–16, for a program that computes the factorial:

```text
FUNCTION f(n:natural):natural;
BEGIN
  IF n=0 THEN f:=1
  ELSE f:=n*f(n-1);
END;
```

| Kind | The meaning is… | Here |
| --- | --- | --- |
| Intended | what the (human) author means; it narrows all possible meanings down to one | "compute the factorial" |
| Formal | a mathematical statement, so properties of the program can be **proven** with deduction rules | f : n ↦ n! |
| Procedural | what happens when the program runs | the steps executed |

## Model-theoretic semantics
Tarski: meaning is an exact, formally defined **interpretation in a model**, an analogue of (part of) the world being modelled (slides 17–19).

| Notation | Read as |
| --- | --- |
| L = (S, ⊨) | a logic is a set of statements S plus an entailment relation ⊨ |
| Φ ⊨ φ | φ is a logical consequence of the set Φ: from Φ follows φ (Φ ⊆ S, φ ∈ S) |
| φ ≡ ψ | {φ} ⊨ ψ and {ψ} ⊨ φ: the two are logically equivalent |

The simplest case, propositional logic: give each atomic statement the value true or false, and define the connectives with **truth tables**:

| p | q | p ∧ q | p ∨ q |
| --- | --- | --- | --- |
| true | true | true | true |
| true | false | false | true |
| false | true | false | true |
| false | false | false | false |

Two examples ★: {p, p → q} ⊨ q (if it rains the street is wet; it rains; so the street is wet), and p ∧ q ≡ q ∧ p. RDFS inference in [2.6](2-6-logical-inference-with-rdfs.html) already worked this way: triples read as sets, and inferred triples are logical consequences.

## Watch out
- **Disjoint, not disjunctive:** slide 4 and the audio say "disjunctive classes". The term is **disjoint** (no common members); a disjunction is an "or"
- **"Intentional semantics"** (slide 14): the usual term is **intended** semantics, the meaning the author intends. *Intensional* (with an s) is a different idea in logic
- **Uniqueness:** slide 7 gives "is mother of" as the example, but a mother can have many children. What is unique is *has mother* (one per person); *is mother of* is its inverse
- **Transitivity in RDFS:** RDFS does chain `rdfs:subClassOf` (2.6), but you can't declare *your own* property, such as *is greater than*, transitive
- **"Usually two parents"** (slide 6): OWL can say "exactly 2" but not "usually"; exceptions need other tools ★
- **Leibniz's letter** is from July 1687, the 17th century (the audio says 18th)

> **My view:** RDFS can only add facts, never rule one out. Logic brings in "not", and with it the most useful thing a reasoner can do: tell you that your data contradicts itself.

## From the lecture
- Slide 5's road users: what RDF can't express is a *closed* class, one with no members outside the listed subclasses
- Without negation "everything is true so far": Harald can't contradict himself
- Leibniz wanted a formal language to replace natural language in arguments, so proofs could show who is right; applying logic to ontologies comes close to that dream
- Russell co-wrote *Principia Mathematica*
- For first-order logic and description logics, model-theoretic semantics gets more complicated, but this is the foundation
- Next: Excursion 4, a brief recap of essential logics

## Sources
Knowledge Graphs (openHPI 2020), Lecture 4.2 (slides and video; the video shows the same slides), Prof. Harald Sack and Dr. Mehwish Alam · [OWL 2 Primer](https://www.w3.org/TR/owl2-primer/), W3C (the OWL terms in the preview) · [OWL-RL for Python](https://github.com/RDFLib/OWL-RL) (the reasoner used above)
