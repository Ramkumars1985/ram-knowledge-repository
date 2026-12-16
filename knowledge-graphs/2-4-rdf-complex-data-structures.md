---
layout: note
title: "2.4 RDF complex data structures"
area: knowledge-graphs
section: "Lecture 2 · Basic semantic technologies"
order: 4
seq: 24
summary: "RDF has open lists called containers (Bag, Seq, Alt with rdf:_1, rdf:_2 …), closed lists called collections (rdf:first, rdf:rest, rdf:nil, written ( ) in Turtle), and reification for statements about statements."
reviewed: 2026-12-17
---

<div class="figure" markdown="0">
<svg viewBox="0 0 640 346" role="img" aria-label="Container versus collection. A Bag links its members with rdf:_1, rdf:_2, rdf:_3 and can take more at any time. A collection chains nodes with rdf:first and rdf:rest and ends in rdf:nil." style="width:100%;max-width:640px;font-family:Inter,system-ui,sans-serif">
<defs><marker id="mA4" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0 0L10 5L0 10z" fill="#534AB7"/></marker><marker id="mG4" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0 0L10 5L0 10z" fill="#0F6E56"/></marker></defs>
<text x="160" y="18" text-anchor="middle" font-size="14" font-weight="700" fill="#26215C">Container = open list</text>
<text x="160" y="35" text-anchor="middle" font-size="12" fill="#888780">rdf:Bag · rdf:Seq · rdf:Alt</text>
<text x="480" y="18" text-anchor="middle" font-size="14" font-weight="700" fill="#26215C">Collection = closed list</text>
<text x="480" y="35" text-anchor="middle" font-size="12" fill="#888780">rdf:first · rdf:rest · rdf:nil</text>
<path d="M322 8 V340" stroke="#B4B2A9" stroke-dasharray="4 4"/>
<rect x="10" y="50" width="160" height="30" rx="8" fill="#E6F1FB" stroke="#378ADD"/><text x="90" y="70" text-anchor="middle" font-size="12" font-weight="600" font-family="ui-monospace,SFMono-Regular,Menlo,monospace" fill="#0C447C">ex:GreenhouseGasses</text>
<path d="M90 80 V132" stroke="#534AB7" stroke-width="1.5" marker-end="url(#mA4)"/><text x="84" y="110" text-anchor="end" font-size="11" font-family="ui-monospace,SFMono-Regular,Menlo,monospace" fill="#3C3489">ex:contain</text>
<path d="M106 150 H128 V252 H182" fill="none" stroke="#0F6E56" stroke-width="1.5" stroke-dasharray="4 3" marker-end="url(#mG4)"/>
<path d="M106 150 H128 V110 H182" fill="none" stroke="#534AB7" stroke-width="1.5" marker-end="url(#mA4)"/>
<path d="M106 150 H182" fill="none" stroke="#534AB7" stroke-width="1.5" marker-end="url(#mA4)"/>
<path d="M106 150 H128 V190 H182" fill="none" stroke="#534AB7" stroke-width="1.5" marker-end="url(#mA4)"/>
<circle cx="90" cy="150" r="16" fill="#FCEBEB" stroke="#A32D2D" stroke-dasharray="3 2"/><text x="90" y="154" text-anchor="middle" font-size="11" font-family="ui-monospace,SFMono-Regular,Menlo,monospace" fill="#A32D2D">[ ]</text>
<text x="155" y="103" text-anchor="middle" font-size="11" font-family="ui-monospace,SFMono-Regular,Menlo,monospace" fill="#3C3489">rdf:_1</text>
<text x="155" y="143" text-anchor="middle" font-size="11" font-family="ui-monospace,SFMono-Regular,Menlo,monospace" fill="#3C3489">rdf:_2</text>
<text x="155" y="183" text-anchor="middle" font-size="11" font-family="ui-monospace,SFMono-Regular,Menlo,monospace" fill="#3C3489">rdf:_3</text>
<text x="155" y="245" text-anchor="middle" font-size="11" font-family="ui-monospace,SFMono-Regular,Menlo,monospace" fill="#0F6E56">rdf:_8</text>
<rect x="184" y="97" width="134" height="26" rx="8" fill="#E6F1FB" stroke="#378ADD"/><text x="251" y="114" text-anchor="middle" font-size="12" font-family="ui-monospace,SFMono-Regular,Menlo,monospace" fill="#0C447C">ex:WaterVapour</text>
<rect x="184" y="137" width="134" height="26" rx="8" fill="#E6F1FB" stroke="#378ADD"/><text x="251" y="154" text-anchor="middle" font-size="12" font-family="ui-monospace,SFMono-Regular,Menlo,monospace" fill="#0C447C">ex:CarbonDioxide</text>
<rect x="184" y="177" width="134" height="26" rx="8" fill="#E6F1FB" stroke="#378ADD"/><text x="251" y="194" text-anchor="middle" font-size="12" font-family="ui-monospace,SFMono-Regular,Menlo,monospace" fill="#0C447C">ex:Methane</text>
<text x="251" y="222" text-anchor="middle" font-size="11" fill="#888780">… up to rdf:_7</text>
<rect x="184" y="239" width="134" height="26" rx="8" fill="#FFFFFF" stroke="#0F6E56" stroke-dasharray="4 3"/><text x="251" y="256" text-anchor="middle" font-size="12" fill="#0F6E56">add one any time</text>
<path d="M90 166 V226" stroke="#534AB7" stroke-width="1.5" marker-end="url(#mA4)"/><text x="84" y="200" text-anchor="end" font-size="11" fill="#5F5E5A"><tspan font-weight="700" font-family="ui-monospace,SFMono-Regular,Menlo,monospace" fill="#3C3489">a</tspan> (rdf:type)</text>
<rect x="57" y="228" width="66" height="28" rx="4" fill="#F1EFE8" stroke="#B4B2A9"/><text x="90" y="247" text-anchor="middle" font-size="12" font-family="ui-monospace,SFMono-Regular,Menlo,monospace" fill="#444441">rdf:Bag</text>
<text x="160" y="334" text-anchor="middle" font-size="12" fill="#5F5E5A">Bag: no order · Seq: ordered · Alt: pick one</text>
<rect x="336" y="50" width="160" height="30" rx="8" fill="#E6F1FB" stroke="#378ADD"/><text x="416" y="70" text-anchor="middle" font-size="12" font-weight="600" font-family="ui-monospace,SFMono-Regular,Menlo,monospace" fill="#0C447C">ex:GreenhouseGasses</text>
<path d="M416 80 V124" stroke="#534AB7" stroke-width="1.5" marker-end="url(#mA4)"/><text x="424" y="106" font-size="11" font-family="ui-monospace,SFMono-Regular,Menlo,monospace" fill="#3C3489">ex:contain</text>
<circle cx="416" cy="140" r="14" fill="#FCEBEB" stroke="#A32D2D" stroke-dasharray="3 2"/><text x="416" y="144" text-anchor="middle" font-size="10" font-family="ui-monospace,SFMono-Regular,Menlo,monospace" fill="#A32D2D">[ ]</text>
<circle cx="416" cy="195" r="14" fill="#FCEBEB" stroke="#A32D2D" stroke-dasharray="3 2"/><text x="416" y="199" text-anchor="middle" font-size="10" font-family="ui-monospace,SFMono-Regular,Menlo,monospace" fill="#A32D2D">[ ]</text>
<circle cx="416" cy="250" r="14" fill="#FCEBEB" stroke="#A32D2D" stroke-dasharray="3 2"/><text x="416" y="254" text-anchor="middle" font-size="10" font-family="ui-monospace,SFMono-Regular,Menlo,monospace" fill="#A32D2D">[ ]</text>
<path d="M430 140 H498" stroke="#534AB7" stroke-width="1.5" marker-end="url(#mA4)"/><text x="464" y="135" text-anchor="middle" font-size="11" font-family="ui-monospace,SFMono-Regular,Menlo,monospace" fill="#3C3489">rdf:first</text>
<path d="M430 195 H498" stroke="#534AB7" stroke-width="1.5" marker-end="url(#mA4)"/><text x="464" y="190" text-anchor="middle" font-size="11" font-family="ui-monospace,SFMono-Regular,Menlo,monospace" fill="#3C3489">rdf:first</text>
<path d="M430 250 H498" stroke="#534AB7" stroke-width="1.5" marker-end="url(#mA4)"/><text x="464" y="245" text-anchor="middle" font-size="11" font-family="ui-monospace,SFMono-Regular,Menlo,monospace" fill="#3C3489">rdf:first</text>
<path d="M416 154 V179" stroke="#534AB7" stroke-width="1.5" marker-end="url(#mA4)"/><text x="408" y="171" text-anchor="end" font-size="11" font-family="ui-monospace,SFMono-Regular,Menlo,monospace" fill="#3C3489">rdf:rest</text>
<path d="M416 209 V234" stroke="#534AB7" stroke-width="1.5" marker-end="url(#mA4)"/><text x="408" y="226" text-anchor="end" font-size="11" font-family="ui-monospace,SFMono-Regular,Menlo,monospace" fill="#3C3489">rdf:rest</text>
<path d="M416 264 V286" stroke="#534AB7" stroke-width="1.5" marker-end="url(#mA4)"/><text x="408" y="280" text-anchor="end" font-size="11" font-family="ui-monospace,SFMono-Regular,Menlo,monospace" fill="#3C3489">rdf:rest</text>
<rect x="500" y="127" width="134" height="26" rx="8" fill="#E6F1FB" stroke="#378ADD"/><text x="567" y="144" text-anchor="middle" font-size="12" font-family="ui-monospace,SFMono-Regular,Menlo,monospace" fill="#0C447C">ex:WaterVapour</text>
<rect x="500" y="182" width="134" height="26" rx="8" fill="#E6F1FB" stroke="#378ADD"/><text x="567" y="199" text-anchor="middle" font-size="12" font-family="ui-monospace,SFMono-Regular,Menlo,monospace" fill="#0C447C">ex:CarbonDioxide</text>
<rect x="500" y="237" width="134" height="26" rx="8" fill="#E6F1FB" stroke="#378ADD"/><text x="567" y="254" text-anchor="middle" font-size="12" font-family="ui-monospace,SFMono-Regular,Menlo,monospace" fill="#0C447C">ex:Methane</text>
<rect x="386" y="288" width="60" height="24" rx="4" fill="#F1EFE8" stroke="#B4B2A9"/><text x="416" y="304" text-anchor="middle" font-size="12" font-family="ui-monospace,SFMono-Regular,Menlo,monospace" fill="#444441">rdf:nil</text>
<text x="480" y="334" text-anchor="middle" font-size="12" fill="#5F5E5A">rdf:first = head · rdf:rest = tail · rdf:nil = end</text>
</svg>
</div>

The figure shows the first three greenhouse gases; the lecture lists seven. In Turtle:

```turtle
@prefix rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#> .
@prefix ex:  <http://example.org/test#> .

# Container (open): numbered members
ex:GreenhouseGasses ex:contain [ a rdf:Bag ; rdf:_1 ex:WaterVapour ; rdf:_2 ex:CarbonDioxide ; rdf:_3 ex:Methane ] .

# Collection (closed): ( ) builds the rdf:first / rdf:rest chain for you
ex:GreenhouseGasses ex:contain ( ex:WaterVapour ex:CarbonDioxide ex:Methane ) .
```

## Key points
- **Lists** enumerate resources or literals; they add no new meaning ("syntactic sugar")
- **Container** = open list: `rdf:Bag`, `rdf:Seq` or `rdf:Alt`, members `rdf:_1`, `rdf:_2` …
- **Collection** = closed list: `rdf:first` and `rdf:rest`, ending in `rdf:nil`
- In Turtle, `( … )` writes a collection and `a` means `rdf:type`
- **Reification** turns a triple into a resource, so you can make statements about it

## Container vs collection

|  | Container | Collection |
| --- | --- | --- |
| Open or closed | open: add members any time | closed: `rdf:nil` marks the end |
| Kinds | `rdf:Bag` (no order), `rdf:Seq` (ordered), `rdf:Alt` (alternatives: pick one) | just one: a list |
| How members hang on | `rdf:_1`, `rdf:_2`, `rdf:_3` … | each node has `rdf:first` (head) and `rdf:rest` (tail) |
| Add a member | use the next number: `rdf:_8` | not intended |
| Turtle shortcut | none: `[ a rdf:Bag ; rdf:_1 … ]` | `( item item item )` |
| Triples for the 7 gases | 9 | 15 |
| Think of it as | a numbered bag of things | a linked list, as in LISP |

Triple counts include the `ex:contain` link and were checked with an RDF parser.

## Containers: open lists
The full example from the slides:

```turtle
@prefix rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#> .
@prefix ex:  <http://example.org/test#> .

ex:GreenhouseGasses ex:contain [   # [ ] = blank node: the container itself
    a rdf:Bag ;                    # a = rdf:type; Bag = no order
    rdf:_1 ex:WaterVapour ;        # member 1
    rdf:_2 ex:CarbonDioxide ;
    rdf:_3 ex:Methane ;
    rdf:_4 ex:NitrousOxide ;
    rdf:_5 ex:Ozone ;
    rdf:_6 ex:Chlorofluorocarbons ;
    rdf:_7 ex:Hydrofluorocarbons   # to extend: add rdf:_8 later
] .
```

- **Three container types:**
  - `rdf:Bag`: order doesn't matter
  - `rdf:Seq`: read in order 1, 2, 3 …
  - `rdf:Alt`: alternatives; only one counts, and any of them can be chosen
- **Membership properties** `rdf:_1`, `rdf:_2` … never run out. The numbers matter for a `Seq`, but a `Bag` ignores them
- **"Open"** means you can always add the next number

## Collections: closed lists
A collection is a chain of blank nodes. Each node has:
- `rdf:first`: the **head**, one item
- `rdf:rest`: the **tail**, the next node (the rest of the list)
- The last `rdf:rest` points to `rdf:nil`: the list ends there

Written out by hand, the chain needs one `[ ]` per item, which gets painful fast:

```turtle
@prefix rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#> .
@prefix ex:  <http://example.org/test#> .

# the long way, for 3 items
ex:GreenhouseGasses ex:contain [
    rdf:first ex:WaterVapour ; rdf:rest [
        rdf:first ex:CarbonDioxide ; rdf:rest [
            rdf:first ex:Methane ; rdf:rest rdf:nil ] ] ] .
```

So Turtle has a shortcut, round brackets:

```turtle
@prefix ex: <http://example.org/test#> .

ex:GreenhouseGasses ex:contain (
    ex:WaterVapour ex:CarbonDioxide ex:Methane ex:NitrousOxide
    ex:Ozone ex:Chlorofluorocarbons ex:Hydrofluorocarbons
) .
```

- Separate items with **spaces**, not commas
- The slides' nested 7-item version and this `( )` version are the same graph (checked with an RDF parser)
- `()` on its own is the empty list, `rdf:nil` ★

## Reification: statements about statements
**Example:** *Wikipedia states that carbon dioxide was discovered by Jan Baptist van Helmont.*

- **Part 1** is a normal triple: `dbr:Carbon_Dioxide dbo:discoveredBy dbr:Jan_Baptist_van_Helmont .`
- **Part 2**, "Wikipedia states ???", needs a whole triple as its object. Writing `dbr:Wikipedia ex:states` followed by the three terms gives five terms, which isn't RDF

**Fix:** give the triple its own resource of type `rdf:Statement`, then describe its three parts:

| Reification property | Slide's meaning | Slot in the original triple | In the example |
| --- | --- | --- | --- |
| `rdf:subject` | the described resource | subject | `dbr:Carbon_Dioxide` |
| `rdf:predicate` | the original property | predicate (= property) | `dbo:discoveredBy` |
| `rdf:object` | the value of the property | object | `dbr:Jan_Baptist_van_Helmont` |

<div class="figure" markdown="0">
<svg viewBox="0 0 640 250" role="img" aria-label="Reification: dbr:Wikipedia ex:states ex:WikiStatement, which has type rdf:Statement and points to the subject dbr:Carbon_Dioxide, the predicate dbo:discoveredBy and the object dbr:Jan_Baptist_van_Helmont" style="width:100%;max-width:640px;font-family:Inter,system-ui,sans-serif">
<defs><marker id="mR4" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0 0L10 5L0 10z" fill="#534AB7"/></marker></defs>
<rect x="318" y="18" width="312" height="204" rx="10" fill="none" stroke="#B4B2A9" stroke-dasharray="5 4"/>
<text x="474" y="240" text-anchor="middle" font-size="12" fill="#888780">the triple being described, now a resource</text>
<rect x="16" y="16" width="150" height="30" rx="8" fill="#E6F1FB" stroke="#378ADD"/><text x="91" y="36" text-anchor="middle" font-size="12" font-family="ui-monospace,SFMono-Regular,Menlo,monospace" fill="#0C447C">dbr:Wikipedia</text>
<path d="M91 46 V96" stroke="#534AB7" stroke-width="1.5" marker-end="url(#mR4)"/><text x="99" y="76" font-size="11" font-family="ui-monospace,SFMono-Regular,Menlo,monospace" fill="#3C3489">ex:states</text>
<rect x="16" y="98" width="150" height="36" rx="9" fill="#EEEDFE" stroke="#534AB7" stroke-width="1.5"/><text x="91" y="121" text-anchor="middle" font-size="12" font-weight="700" font-family="ui-monospace,SFMono-Regular,Menlo,monospace" fill="#26215C">ex:WikiStatement</text>
<path d="M91 134 V178" stroke="#534AB7" stroke-width="1.5" marker-end="url(#mR4)"/><text x="99" y="161" font-size="11" fill="#5F5E5A"><tspan font-weight="700" font-family="ui-monospace,SFMono-Regular,Menlo,monospace" fill="#3C3489">a</tspan> (rdf:type)</text>
<rect x="31" y="180" width="120" height="28" rx="4" fill="#F1EFE8" stroke="#B4B2A9"/><text x="91" y="199" text-anchor="middle" font-size="12" font-family="ui-monospace,SFMono-Regular,Menlo,monospace" fill="#444441">rdf:Statement</text>
<path d="M166 116 H204 V45 H326" fill="none" stroke="#534AB7" stroke-width="1.5" marker-end="url(#mR4)"/>
<path d="M166 116 H326" fill="none" stroke="#534AB7" stroke-width="1.5" marker-end="url(#mR4)"/>
<path d="M166 116 H204 V187 H326" fill="none" stroke="#534AB7" stroke-width="1.5" marker-end="url(#mR4)"/>
<text x="265" y="40" text-anchor="middle" font-size="11" font-family="ui-monospace,SFMono-Regular,Menlo,monospace" fill="#3C3489">rdf:subject</text>
<text x="265" y="111" text-anchor="middle" font-size="11" font-family="ui-monospace,SFMono-Regular,Menlo,monospace" fill="#3C3489">rdf:predicate</text>
<text x="265" y="182" text-anchor="middle" font-size="11" font-family="ui-monospace,SFMono-Regular,Menlo,monospace" fill="#3C3489">rdf:object</text>
<rect x="328" y="30" width="220" height="30" rx="8" fill="#E6F1FB" stroke="#378ADD"/><text x="438" y="50" text-anchor="middle" font-size="12" font-family="ui-monospace,SFMono-Regular,Menlo,monospace" fill="#0C447C">dbr:Carbon_Dioxide</text>
<rect x="328" y="101" width="220" height="30" rx="8" fill="#EEEDFE" stroke="#7F77DD"/><text x="438" y="121" text-anchor="middle" font-size="12" font-family="ui-monospace,SFMono-Regular,Menlo,monospace" fill="#3C3489">dbo:discoveredBy</text>
<rect x="328" y="172" width="220" height="30" rx="8" fill="#E6F1FB" stroke="#378ADD"/><text x="438" y="192" text-anchor="middle" font-size="12" font-family="ui-monospace,SFMono-Regular,Menlo,monospace" fill="#0C447C">dbr:Jan_Baptist_van_Helmont</text>
<text x="556" y="50" font-size="12" fill="#888780">subject</text>
<text x="556" y="114" font-size="12" fill="#888780">predicate</text><text x="556" y="128" font-size="12" font-weight="600" fill="#3C3489">= property</text>
<text x="556" y="192" font-size="12" fill="#888780">object</text>
</svg>
</div>

```turtle
@prefix rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#> .
@prefix dbr: <http://dbpedia.org/resource/> .
@prefix dbo: <http://dbpedia.org/ontology/> .
@prefix ex:  <http://example.org/test#> .

dbr:Wikipedia ex:states ex:WikiStatement .        # who says it

ex:WikiStatement a rdf:Statement ;                # the triple, as a resource
    rdf:subject   dbr:Carbon_Dioxide ;            # subject
    rdf:predicate dbo:discoveredBy ;              # predicate (= property)
    rdf:object    dbr:Jan_Baptist_van_Helmont .   # object
```

**Use it for:**
- **Provenance:** who said what, and when
- **Reliability and trust:** a claim from Wikipedia carries more weight than one from a random web page
- **Metadata** about a statement: source, date, confidence

**Be careful:**
- Properties and classes get turned into instances, which can cause **type conflicts**
- A statement can talk about itself, which leads to **infinite recursion and cycles**. Parsers and reasoners then loop forever

**★ Other ways to do this today (not in the lecture):**
- **Named graphs:** put the triple in a graph and describe the graph. TriG and N-Quads exist for this ([2.3](2-3-rdf-turtle-serialization.html))
- **RDF 1.2:** adds `<< … >>` syntax to Turtle for talking about a triple directly

## Watch out
- **Reification doesn't assert the fact.** The five triples above don't say that van Helmont discovered carbon dioxide, only that Wikipedia states it. If you also claim it, add the plain triple too (checked: the parsed graph doesn't contain it)
- **No commas inside `( )`:** `( ex:A , ex:B )` is a syntax error
- **Slide typo:** slides 13 and 14 write `@prefix dbr <…>` and `@prefix dbo <…>` without the colon, so a parser rejects the file. The correct form is `@prefix dbr: <…>`
- **"Closed" is a convention:** RDF can't stop anyone adding triples; `rdf:nil` only marks where the list ends
- **Slide 10** calls van Helmont a Dutch chemist; he was Flemish, from Brussels

> **My view:** Open = container (`rdf:_1`, `rdf:_2` …), closed = collection (`( )`). Reification answers "who said this?", but at four extra triples per fact.

## From the lecture
- Lists let you talk about the enumeration as a whole, not just its members
- Collections copy linked lists from programming: a head and a recursive tail, as in LISP
- The nested-bracket form is "really painful" to write, which is why Turtle offers `( )`
- Predicate and property get mixed up here. The lecture says RDFS (2.5) keeps them apart, and `rdf:predicate` is only used for reification. In short: the *predicate* is the slot in the triple; the *property* is the thing that fills it
- Next, 2.5: build your own vocabulary with RDFS (RDF Schema)

## Sources
Knowledge Graphs (openHPI 2020), Lecture 2.4 (slides and video), Prof. Harald Sack and Dr. Mehwish Alam · [RDF 1.1 Concepts](https://www.w3.org/TR/rdf11-concepts/), W3C · [RDF Schema 1.1](https://www.w3.org/TR/rdf-schema/) (containers, collections, reification), W3C · [RDF 1.1 Turtle](https://www.w3.org/TR/turtle/), W3C
