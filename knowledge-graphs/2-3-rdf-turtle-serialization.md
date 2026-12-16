---
layout: note
title: "2.3 RDF Turtle serialization"
area: knowledge-graphs
section: "Lecture 2 · Basic semantic technologies"
order: 3
seq: 23
summary: "Turtle is the short, readable way to write RDF: prefixes and a base shorten URIs, ; and , save repeating the subject or predicate, and [ ] or _: write blank nodes."
reviewed: 2026-12-16
---

<div class="figure" markdown="0">
<svg viewBox="0 0 640 300" role="img" aria-label="How Turtle punctuation groups triples: semicolon for the next predicate of the same subject, comma for the next object of the same predicate, period to end" style="width:100%;max-width:640px;font-family:Inter,system-ui,sans-serif">
<text x="106" y="14" text-anchor="middle" font-size="12" fill="#888780">subject</text><text x="316" y="14" text-anchor="middle" font-size="12" fill="#888780">predicate <tspan fill="#3C3489" font-weight="600">= property</tspan></text><text x="522" y="14" text-anchor="middle" font-size="12" fill="#888780">object</text>
<path d="M196 124 C 216 124, 216 42, 236 42" fill="none" stroke="#B4B2A9" stroke-width="1.2"/>
<path d="M196 124 C 216 124, 216 94, 236 94" fill="none" stroke="#B4B2A9" stroke-width="1.2"/>
<path d="M196 124 C 216 124, 216 198, 236 198" fill="none" stroke="#B4B2A9" stroke-width="1.2"/>
<path d="M396 42 H424" stroke="#B4B2A9" stroke-width="1.2"/>
<path d="M396 94 H424" stroke="#B4B2A9" stroke-width="1.2"/>
<path d="M396 198 C 410 198, 410 146, 424 146" fill="none" stroke="#B4B2A9" stroke-width="1.2"/>
<path d="M396 198 H424" stroke="#B4B2A9" stroke-width="1.2"/>
<path d="M396 198 C 410 198, 410 250, 424 250" fill="none" stroke="#B4B2A9" stroke-width="1.2"/>
<rect x="16" y="100" width="180" height="48" rx="9" fill="#E6F1FB" stroke="#378ADD"/><text x="106" y="129" text-anchor="middle" font-size="14" font-weight="600" font-family="ui-monospace,SFMono-Regular,Menlo,monospace" fill="#0C447C">&lt;Greenhouse_effect&gt;</text>
<rect x="236" y="26" width="160" height="32" rx="8" fill="#EEEDFE" stroke="#7F77DD"/><text x="316" y="47" text-anchor="middle" font-size="13" font-family="ui-monospace,SFMono-Regular,Menlo,monospace" fill="#3C3489">dbo:discoveredIn</text>
<text x="630" y="48" text-anchor="middle" font-size="20" font-weight="700" font-family="ui-monospace,SFMono-Regular,Menlo,monospace" fill="#A32D2D">;</text>
<rect x="236" y="78" width="160" height="32" rx="8" fill="#EEEDFE" stroke="#7F77DD"/><text x="316" y="99" text-anchor="middle" font-size="13" font-family="ui-monospace,SFMono-Regular,Menlo,monospace" fill="#3C3489">dbo:discoverer</text>
<text x="630" y="100" text-anchor="middle" font-size="20" font-weight="700" font-family="ui-monospace,SFMono-Regular,Menlo,monospace" fill="#A32D2D">;</text>
<rect x="236" y="182" width="160" height="32" rx="8" fill="#EEEDFE" stroke="#7F77DD"/><text x="316" y="203" text-anchor="middle" font-size="13" font-family="ui-monospace,SFMono-Regular,Menlo,monospace" fill="#3C3489">dct:subject</text>
<rect x="424" y="26" width="196" height="32" rx="4" fill="#F1EFE8" stroke="#B4B2A9"/><text x="522" y="47" text-anchor="middle" font-size="13" font-family="ui-monospace,SFMono-Regular,Menlo,monospace" fill="#444441">"1824"</text>
<rect x="424" y="78" width="196" height="32" rx="8" fill="#E6F1FB" stroke="#378ADD"/><text x="522" y="99" text-anchor="middle" font-size="13" font-family="ui-monospace,SFMono-Regular,Menlo,monospace" fill="#0C447C">&lt;Joseph_Fourier&gt;</text>
<rect x="424" y="130" width="196" height="32" rx="8" fill="#E6F1FB" stroke="#378ADD"/><text x="522" y="151" text-anchor="middle" font-size="13" font-family="ui-monospace,SFMono-Regular,Menlo,monospace" fill="#0C447C">dbc:Atmosphere</text>
<text x="630" y="150" text-anchor="middle" font-size="20" font-weight="700" font-family="ui-monospace,SFMono-Regular,Menlo,monospace" fill="#A32D2D">,</text>
<rect x="424" y="182" width="196" height="32" rx="8" fill="#E6F1FB" stroke="#378ADD"/><text x="522" y="203" text-anchor="middle" font-size="13" font-family="ui-monospace,SFMono-Regular,Menlo,monospace" fill="#0C447C">dbc:Climate_change</text>
<text x="630" y="202" text-anchor="middle" font-size="20" font-weight="700" font-family="ui-monospace,SFMono-Regular,Menlo,monospace" fill="#A32D2D">,</text>
<rect x="424" y="234" width="196" height="32" rx="8" fill="#E6F1FB" stroke="#378ADD"/><text x="522" y="255" text-anchor="middle" font-size="12" font-family="ui-monospace,SFMono-Regular,Menlo,monospace" fill="#0C447C">dbc:Atmospheric_radiation</text>
<text x="630" y="254" text-anchor="middle" font-size="20" font-weight="700" font-family="ui-monospace,SFMono-Regular,Menlo,monospace" fill="#A32D2D">.</text>
<text x="16" y="292" font-size="16" font-weight="700" font-family="ui-monospace,SFMono-Regular,Menlo,monospace" fill="#A32D2D">;</text><text x="30" y="291" font-size="12" fill="#5F5E5A">same subject, next predicate</text>
<text x="212" y="292" font-size="16" font-weight="700" font-family="ui-monospace,SFMono-Regular,Menlo,monospace" fill="#A32D2D">,</text><text x="226" y="291" font-size="12" fill="#5F5E5A">same subject and predicate, next object</text>
<text x="476" y="292" font-size="16" font-weight="700" font-family="ui-monospace,SFMono-Regular,Menlo,monospace" fill="#A32D2D">.</text><text x="490" y="291" font-size="12" fill="#5F5E5A">statement ends</text>
</svg>
</div>

The figure, written in Turtle (5 triples, one statement):

```turtle
@prefix dbo: <http://dbpedia.org/ontology/> .
@prefix dct: <http://purl.org/dc/terms/> .
@prefix dbc: <http://dbpedia.org/category/> .
@base <http://dbpedia.org/resource/> .

<Greenhouse_effect> dbo:discoveredIn "1824" ;
    dbo:discoverer <Joseph_Fourier> ;
    dct:subject dbc:Atmosphere , dbc:Climate_change , dbc:Atmospheric_radiation .
```

## Key points
- **Serialization** = writing the RDF graph down as a file; same graph, many syntaxes
- **Turtle** (Terse RDF Triple Language) extends N-Triples with shortcuts for readability
- `@prefix` and `@base` shorten long URIs
- `;` repeats the subject, `,` repeats subject and predicate, `.` ends
- **Blank nodes** (`[ ]`, `_:id`) group values that belong together

## What serialization means
RDF itself is the **data model**: nodes and edges. A **serialization** is the file syntax you use to write that graph down, so machines can store, send or parse it. Two files can look completely different and still hold exactly the same triples: the N-Triples and Turtle versions below are the same graph (checked with an RDF parser).

## Turtle cheat sheet

| Write | Meaning | Example |
| --- | --- | --- |
| `<…>` | a full URI (or IRI) | `<http://dbpedia.org/resource/Earth>` |
| `@prefix p: <…> .` | declare a short prefix for a namespace | `@prefix dbo: <http://dbpedia.org/ontology/> .` |
| `p:name` | a prefixed name | `dbo:discoverer` |
| `@base <…> .` | base for relative URIs | then `<Earth>` = `<http://dbpedia.org/resource/Earth>` |
| `.` | end of a statement | `<Greenhouse_effect> dbo:discoveredIn "1824" .` |
| `;` | same subject, next predicate (predicate list) | `… "1824" ; dbo:discoverer <Joseph_Fourier> .` |
| `,` | same subject and predicate, next object (object list) | `dct:subject dbc:Atmosphere , dbc:Climate_change .` |
| `"…"@en` | text with a language tag | `"Carbon dioxide"@en` |
| `"…"^^type` | typed literal | `"-78.5"^^xsd:double` |
| `[ … ]` | blank node with no name | `[ dbo:discoverer <Joseph_Black> ]` |
| `_:id` | blank node with a local label (this file only) | `_:d1` |
| `a` ★ | short for `rdf:type` | `<Earth> a dbo:Planet .` |
| `#` ★ | comment to the end of the line | `# my note` |

★ Not in the lecture, but you'll see it in most real Turtle files.

## From N-Triples to Turtle
**Before:** N-Triples, two triples with full URIs.

```
<http://dbpedia.org/resource/Greenhouse_effect> <http://dbpedia.org/ontology/discoveredIn> "1824" .
<http://dbpedia.org/resource/Greenhouse_effect> <http://dbpedia.org/ontology/discoverer> <http://dbpedia.org/resource/Joseph_Fourier> .
```

**After:** Turtle, the same two triples.

```turtle
@prefix dbo: <http://dbpedia.org/ontology/> .   # prefix: dbo: now means this URI
@base <http://dbpedia.org/resource/> .          # base: <X> means <http://dbpedia.org/resource/X>

<Greenhouse_effect> dbo:discoveredIn "1824" ;   # ; = same subject, next predicate
    dbo:discoverer <Joseph_Fourier> .           # . = statement ends
```

## Typed literals

```turtle
@prefix dbo:  <http://dbpedia.org/ontology/> .
@prefix xsd:  <http://www.w3.org/2001/XMLSchema#> .
@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .
@base <http://dbpedia.org/resource/> .

<Carbon_dioxide> dbo:sublimationTemperature "-78.5"^^xsd:double ;
    dbo:molarMass "44.009"^^xsd:double ;
    dbo:discovered "1640"^^xsd:gYear ;
    rdfs:label "Carbon dioxide"@en .
```

- `^^` plus a datatype URI: a number, a date and so on, from XML Schema (`xsd:`)
- `@` plus a language code: `@en`, `@de`
- A year on its own is `xsd:gYear`. The slides write `"1640-00-00"^^xsd:date`, which isn't a valid date, and a parser flags it

## Blank nodes for facts that belong together
**Problem:** carbon dioxide was discovered by Jan Baptist van Helmont in 1640, and again by Joseph Black in 1750. Hang both discoverers and both dates straight on carbon dioxide, and nothing says which date goes with whom.

**Fix:** one blank node per discovery, holding one discoverer and one date.

<div class="figure" markdown="0">
<svg viewBox="0 0 640 214" role="img" aria-label="Carbon dioxide with two blank nodes, each linking one discoverer to one date" style="width:100%;max-width:640px;font-family:Inter,system-ui,sans-serif">
<defs><marker id="mB3" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0 0L10 5L0 10z" fill="#534AB7"/></marker></defs>
<rect x="16" y="80" width="160" height="40" rx="9" fill="#E6F1FB" stroke="#378ADD"/><text x="96" y="105" text-anchor="middle" font-size="13" font-weight="600" font-family="ui-monospace,SFMono-Regular,Menlo,monospace" fill="#0C447C">&lt;Carbon_dioxide&gt;</text>
<path d="M178 100 L262 58" stroke="#534AB7" stroke-width="1.5" marker-end="url(#mB3)"/><text x="226" y="66" text-anchor="end" font-size="12" font-family="ui-monospace,SFMono-Regular,Menlo,monospace" fill="#3C3489">dbo:discovery</text>
<path d="M178 100 L262 142" stroke="#534AB7" stroke-width="1.5" marker-end="url(#mB3)"/><text x="226" y="146" text-anchor="end" font-size="12" font-family="ui-monospace,SFMono-Regular,Menlo,monospace" fill="#3C3489">dbo:discovery</text>
<circle cx="280" cy="50" r="18" fill="#FCEBEB" stroke="#A32D2D" stroke-dasharray="3 2"/><text x="280" y="54" text-anchor="middle" font-size="11" font-family="ui-monospace,SFMono-Regular,Menlo,monospace" fill="#A32D2D">_:d1</text>
<circle cx="280" cy="150" r="18" fill="#FCEBEB" stroke="#A32D2D" stroke-dasharray="3 2"/><text x="280" y="154" text-anchor="middle" font-size="11" font-family="ui-monospace,SFMono-Regular,Menlo,monospace" fill="#A32D2D">_:d2</text>
<path d="M299 46 L428 28" stroke="#534AB7" stroke-width="1.5" marker-end="url(#mB3)"/><text x="350" y="25" text-anchor="middle" font-size="12" font-family="ui-monospace,SFMono-Regular,Menlo,monospace" fill="#3C3489">dbo:discoverer</text>
<path d="M299 54 L428 66" stroke="#534AB7" stroke-width="1.5" marker-end="url(#mB3)"/><text x="363" y="81" text-anchor="middle" font-size="12" font-family="ui-monospace,SFMono-Regular,Menlo,monospace" fill="#3C3489">dbo:discoveredIn</text>
<path d="M299 146 L428 134" stroke="#534AB7" stroke-width="1.5" marker-end="url(#mB3)"/><text x="350" y="126" text-anchor="middle" font-size="12" font-family="ui-monospace,SFMono-Regular,Menlo,monospace" fill="#3C3489">dbo:discoverer</text>
<path d="M299 154 L428 174" stroke="#534AB7" stroke-width="1.5" marker-end="url(#mB3)"/><text x="363" y="190" text-anchor="middle" font-size="12" font-family="ui-monospace,SFMono-Regular,Menlo,monospace" fill="#3C3489">dbo:discoveredIn</text>
<rect x="430" y="12" width="200" height="30" rx="8" fill="#E6F1FB" stroke="#378ADD"/><text x="530" y="32" text-anchor="middle" font-size="12" font-family="ui-monospace,SFMono-Regular,Menlo,monospace" fill="#0C447C">&lt;Jan_Baptist_van_Helmont&gt;</text>
<rect x="430" y="52" width="200" height="30" rx="4" fill="#F1EFE8" stroke="#B4B2A9"/><text x="530" y="72" text-anchor="middle" font-size="12" font-family="ui-monospace,SFMono-Regular,Menlo,monospace" fill="#444441">"1640"^^xsd:gYear</text>
<rect x="430" y="120" width="200" height="30" rx="8" fill="#E6F1FB" stroke="#378ADD"/><text x="530" y="140" text-anchor="middle" font-size="12" font-family="ui-monospace,SFMono-Regular,Menlo,monospace" fill="#0C447C">&lt;Joseph_Black&gt;</text>
<rect x="430" y="160" width="200" height="30" rx="4" fill="#F1EFE8" stroke="#B4B2A9"/><text x="530" y="180" text-anchor="middle" font-size="12" font-family="ui-monospace,SFMono-Regular,Menlo,monospace" fill="#444441">"1750"^^xsd:gYear</text>
<text x="320" y="208" text-anchor="middle" font-size="12" fill="#888780">each blank node ties one discoverer to one date</text>
</svg>
</div>

Three ways to write blank nodes (prefixes as above):

1. **`[]` as the subject:** `[] dbo:discoverer <Jan_Baptist_van_Helmont> ; dbo:discoveredIn "1640"^^xsd:gYear .`
2. **Nested `[ ]` as objects:**

   ```turtle
   <Carbon_dioxide> dbo:discovery
       [ dbo:discoverer <Jan_Baptist_van_Helmont> ; dbo:discoveredIn "1640"^^xsd:gYear ] ,
       [ dbo:discoverer <Joseph_Black> ; dbo:discoveredIn "1750"^^xsd:gYear ] .
   ```

3. **Labelled `_:` nodes:**

   ```turtle
   <Carbon_dioxide> dbo:discovery _:d1 , _:d2 .
   _:d1 dbo:discoverer <Jan_Baptist_van_Helmont> ; dbo:discoveredIn "1640"^^xsd:gYear .
   _:d2 dbo:discoverer <Joseph_Black> ; dbo:discoveredIn "1750"^^xsd:gYear .
   ```

Versions 2 and 3 are the same graph (checked with an RDF parser). The lecture calls labelled nodes "dereferenceable" blank nodes, but their labels only work inside one file: no one outside can point to `_:d1`.

## Formats at a glance

| Format | Looks like | Good for |
| --- | --- | --- |
| Turtle (`.ttl`) | prefixes plus `;` and `,` shortcuts | writing and reading by hand, ontologies |
| N-Triples (`.nt`) | one triple per line, full URIs | streaming and simple parsing; verbose |
| JSON-LD | JSON with an `@context` | web APIs and JavaScript |
| N-Quads | N-Triples plus a 4th term: the graph name | datasets with several named graphs |
| TriG | Turtle plus `{ }` blocks for named graphs | the same, in readable form |
| RDF/XML | the original W3C XML syntax | older tools; hard to edit by hand |
| HDT, RDF Thrift | compressed binary | small files and fast loading, not reading |

More on how the formats relate: [2.2](2-2-how-to-represent-simple-facts-with-rdf.html).

## Watch out
- Every statement ends with `.`; a missing one makes the parser stop with an error
- Declare each prefix before you use it
- The `xsd:` namespace is `http://www.w3.org/2001/XMLSchema#` (the slides have `w3c.org`)
- `_:` labels are local: the same label in another file is a different node
- Slide 16 writes `<John_Black>`; it should be `<Joseph_Black>`

> **My view:** Learn Turtle's three punctuation marks first: once `.`, `;` and `,` click, any Turtle file becomes readable.

## From the lecture
- **IRIs** are the internationalized version of URIs: they also allow non-English characters
- Turtle is much easier to read than large RDF/XML or N-Triples files, which is why the course uses it
- Blank nodes also work as **auxiliary nodes** for things that don't need a name
- Some say never use blank nodes and always mint a proper URI; the cost is data full of IDs nobody uses. Both have pros and cons
- Next, 2.4: more complex data structures in RDF

## Sources
Knowledge Graphs (openHPI 2020), Lecture 2.3 (slides and video), Prof. Harald Sack and Dr. Mehwish Alam · [RDF 1.1 Turtle](https://www.w3.org/TR/turtle/), W3C · [JSON-LD 1.1](https://www.w3.org/TR/json-ld11/), W3C
