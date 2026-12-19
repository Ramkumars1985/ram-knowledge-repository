---
layout: note
title: "Excursion 2 · DBpedia: Wikipedia as a knowledge graph"
area: knowledge-graphs
section: "Lecture 3 · Querying RDF with SPARQL"
order: 1.5
seq: 31.5
summary: "DBpedia turns Wikipedia into RDF: one URI per article, infobox rows become triples, and two hierarchies sort it all: ontology classes and Wikipedia categories."
reviewed: 2026-12-19
---

<div class="figure" markdown="0">
<svg viewBox="0 0 640 262" role="img" aria-label="How DBpedia turns a Wikipedia infobox into a triple: the page An Inconvenient Truth becomes the subject dbr:An_Inconvenient_Truth, the infobox key Directed by becomes the predicate dbp:director, mapped to dbo:director, and the linked value Davis Guggenheim becomes the object dbr:Davis_Guggenheim." style="width:100%;max-width:640px;font-family:Inter,system-ui,sans-serif">
<defs><marker id="mE2" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0 0L10 5L0 10z" fill="#534AB7"/></marker></defs>
<rect x="16" y="12" width="212" height="196" rx="6" fill="#fff" stroke="#B4B2A9"/>
<text x="122" y="34" text-anchor="middle" font-size="13" font-weight="700" fill="#26215C">An Inconvenient Truth</text>
<rect x="66" y="44" width="112" height="56" fill="#F1EFE8" stroke="#D3D1C7"/><text x="122" y="76" text-anchor="middle" font-size="11" fill="#888780">poster</text>
<rect x="20" y="112" width="204" height="21" fill="#EEEDFE"/>
<g font-size="11.5"><text x="26" y="127" font-weight="700" fill="#444441">Directed by</text><text x="108" y="127" fill="#0C447C" text-decoration="underline">Davis Guggenheim</text>
<text x="26" y="150" font-weight="700" fill="#444441">Written by</text><text x="108" y="150" fill="#0C447C" text-decoration="underline">Al Gore</text>
<text x="26" y="172" font-weight="700" fill="#444441">Starring</text><text x="108" y="172" fill="#0C447C" text-decoration="underline">Al Gore</text>
<text x="26" y="194" font-weight="700" fill="#444441">Release date</text><text x="108" y="194" fill="#444441">May 24, 2006</text></g>
<text x="122" y="222" text-anchor="middle" font-size="11" fill="#888780">Wikipedia infobox (slide 12)</text>
<g font-family="ui-monospace,SFMono-Regular,Menlo,monospace">
<rect x="356" y="12" width="268" height="46" rx="7" fill="#EEEDFE" stroke="#7F77DD"/><text x="368" y="28" font-size="10.5" font-family="Inter,system-ui,sans-serif" fill="#888780">subject</text><text x="368" y="48" font-size="12.5" fill="#26215C">dbr:An_Inconvenient_Truth</text>
<rect x="356" y="86" width="268" height="58" rx="7" fill="#EEEDFE" stroke="#7F77DD"/><text x="368" y="102" font-size="10.5" font-family="Inter,system-ui,sans-serif" fill="#888780">predicate (= property)</text><text x="368" y="121" font-size="12.5" font-weight="700" fill="#3C3489">dbp:director</text><text x="368" y="137" font-size="11" font-family="Inter,system-ui,sans-serif" fill="#5F5E5A">mapped to the ontology: dbo:director</text>
<rect x="356" y="166" width="268" height="46" rx="7" fill="#EEEDFE" stroke="#7F77DD"/><text x="368" y="182" font-size="10.5" font-family="Inter,system-ui,sans-serif" fill="#888780">object</text><text x="368" y="202" font-size="12.5" fill="#26215C">dbr:Davis_Guggenheim</text>
</g>
<path d="M230 30 L352 35" stroke="#534AB7" stroke-width="1.5" marker-end="url(#mE2)"/>
<path d="M230 119 L352 115" stroke="#534AB7" stroke-width="1.5" marker-end="url(#mE2)"/>
<path d="M230 126 L352 186" stroke="#534AB7" stroke-width="1.5" marker-end="url(#mE2)"/>
<g font-size="11" fill="#5F5E5A" text-anchor="middle"><text x="291" y="24">article title</text><text x="291" y="110">infobox key</text><text x="268" y="174">linked value</text></g>
<rect x="8" y="230" width="624" height="28" rx="6" fill="#F1EFE8"/>
<text x="320" y="249" text-anchor="middle" font-size="12.5" font-family="ui-monospace,SFMono-Regular,Menlo,monospace" fill="#26215C">dbr:An_Inconvenient_Truth <tspan font-weight="700" fill="#3C3489">dbp:director</tspan> dbr:Davis_Guggenheim .</text>
</svg>
</div>

Every infobox row of a Wikipedia article becomes one triple.

## Key points
- **DBpedia** (since 2007) extracts structured data from Wikipedia and publishes it as RDF
- One Wikipedia article = one DBpedia URI, e.g. `dbr:Carbon_dioxide`
- Infobox rows become triples: key = predicate (= property), value = object
- Two hierarchies: **ontology classes** (`rdf:type`) and **Wikipedia categories** (`dct:subject`)
- It is a central **hub** of the Linked Open Data cloud: many datasets link to it

## DBpedia in numbers
English DBpedia, January 2020 (slide 5):

| Kind of thing | Count |
| --- | --- |
| Things described | 6.6 million |
| … classified in the ontology | 5.5 million |
| Persons | 1.5 million |
| Places (513,000 populated places) | 840,000 |
| Creative works (139,000 music albums, 111,000 films, 21,000 video games) | 496,000 |
| Organizations (70,000 companies, 55,000 educational institutions) | 286,000 |
| Species | 306,000 |
| Diseases | 6,000 |

## One thing, three URLs
Slide 8, for the Wikipedia article `en.wikipedia.org/wiki/Carbon_dioxide`:

| URL | What it is | Use it for |
| --- | --- | --- |
| `dbpedia.org/resource/Carbon_dioxide` | the entity identifier: the thing itself | subjects and objects in triples and queries |
| `dbpedia.org/page/Carbon_dioxide` | HTML version | reading in a browser |
| `dbpedia.org/data/Carbon_dioxide` | RDF/XML version | loading into a program |

Opening the `/resource/` URL redirects you to `/page/` or `/data/`, depending on what you asked for: content negotiation, as in [2.1](2-1-how-to-identify-and-access-things.html).

## The prefixes you will meet

| Prefix | Namespace | Holds |
| --- | --- | --- |
| `dbr:` | `http://dbpedia.org/resource/` | things: one per Wikipedia article |
| `dbo:` | `http://dbpedia.org/ontology/` | ontology classes and clean, mapped properties |
| `dbp:` | `http://dbpedia.org/property/` | raw infobox properties, named after the infobox keys |
| `dbc:` | `http://dbpedia.org/resource/Category:` | Wikipedia categories |
| `dct:` | `http://purl.org/dc/terms/` | Dublin Core: `dct:subject` links a thing to its categories |
| `skos:` | `http://www.w3.org/2004/02/skos/core#` | `skos:broader` links a category to a wider one |

## Two hierarchies

<div class="figure" markdown="0">
<svg viewBox="0 0 640 300" role="img" aria-label="Two hierarchies above dbr:Carbon_dioxide. Left, DBpedia ontology classes: rdf:type dbo:ChemicalCompound, which is rdfs:subClassOf dbo:ChemicalSubstance, which is rdfs:subClassOf owl:Thing. Right, Wikipedia categories: dct:subject dbc:Greenhouse_gases, skos:broader dbc:Climate_change, skos:broader dbc:Global_environmental_issues." style="width:100%;max-width:640px;font-family:Inter,system-ui,sans-serif">
<defs><marker id="mE2b" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0 0L10 5L0 10z" fill="#534AB7"/></marker><marker id="mE2g" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0 0L10 5L0 10z" fill="#888780"/></marker></defs>
<rect x="8" y="8" width="308" height="284" rx="8" fill="#fff" stroke="#D3D1C7"/><rect x="324" y="8" width="308" height="284" rx="8" fill="#fff" stroke="#D3D1C7"/>
<text x="162" y="28" text-anchor="middle" font-size="13" font-weight="700" fill="#0C447C">DBpedia ontology classes</text><text x="162" y="44" text-anchor="middle" font-size="11" fill="#5F5E5A">built by the DBpedia community</text>
<text x="478" y="28" text-anchor="middle" font-size="13" font-weight="700" fill="#444441">Wikipedia categories</text><text x="478" y="44" text-anchor="middle" font-size="11" fill="#5F5E5A">built by Wikipedia editors</text>
<g font-size="12" font-family="ui-monospace,SFMono-Regular,Menlo,monospace" text-anchor="middle">
<rect x="62" y="56" width="200" height="26" rx="6" fill="#EEEDFE" stroke="#7F77DD"/><text x="162" y="73" fill="#26215C">dbr:Carbon_dioxide</text>
<rect x="62" y="114" width="200" height="26" rx="6" fill="#E6F1FB" stroke="#378ADD"/><text x="162" y="131" fill="#0C447C">dbo:ChemicalCompound</text>
<rect x="62" y="172" width="200" height="26" rx="6" fill="#E6F1FB" stroke="#378ADD"/><text x="162" y="189" fill="#0C447C">dbo:ChemicalSubstance</text>
<rect x="62" y="230" width="200" height="26" rx="6" fill="#E6F1FB" stroke="#378ADD"/><text x="162" y="247" fill="#0C447C">owl:Thing</text>
<rect x="378" y="56" width="200" height="26" rx="6" fill="#EEEDFE" stroke="#7F77DD"/><text x="478" y="73" fill="#26215C">dbr:Carbon_dioxide</text>
<rect x="368" y="114" width="220" height="26" rx="6" fill="#F1EFE8" stroke="#B4B2A9"/><text x="478" y="131" fill="#444441">dbc:Greenhouse_gases</text>
<rect x="368" y="172" width="220" height="26" rx="6" fill="#F1EFE8" stroke="#B4B2A9"/><text x="478" y="189" fill="#444441">dbc:Climate_change</text>
<rect x="352" y="230" width="252" height="26" rx="6" fill="#F1EFE8" stroke="#B4B2A9"/><text x="478" y="247" fill="#444441">dbc:Global_environmental_issues</text>
</g>
<path d="M162 84 V110" stroke="#534AB7" stroke-width="1.5" marker-end="url(#mE2b)"/><path d="M162 142 V168" stroke="#534AB7" stroke-width="1.5" marker-end="url(#mE2b)"/><path d="M162 200 V226" stroke="#534AB7" stroke-width="1.5" marker-end="url(#mE2b)"/>
<path d="M478 84 V110" stroke="#888780" stroke-width="1.5" marker-end="url(#mE2g)"/><path d="M478 142 V168" stroke="#888780" stroke-width="1.5" marker-end="url(#mE2g)"/><path d="M478 200 V226" stroke="#888780" stroke-width="1.5" marker-end="url(#mE2g)"/>
<g font-size="11" font-family="ui-monospace,SFMono-Regular,Menlo,monospace"><text x="170" y="101" fill="#3C3489">rdf:type</text><text x="170" y="159" fill="#3C3489">rdfs:subClassOf</text><text x="170" y="217" fill="#3C3489">rdfs:subClassOf</text>
<text x="486" y="101" fill="#5F5E5A">dct:subject</text><text x="486" y="159" fill="#5F5E5A">skos:broader</text><text x="486" y="217" fill="#5F5E5A">skos:broader</text></g>
<text x="162" y="280" text-anchor="middle" font-size="11.5" fill="#0C447C">classes: RDFS inference applies</text><text x="478" y="280" text-anchor="middle" font-size="11.5" fill="#5F5E5A">topics: broader is not subClassOf</text>
</svg>
</div>

| | Ontology classes (slide 10) | Wikipedia categories (slide 11) |
| --- | --- | --- |
| From the thing | `rdf:type` | `dct:subject` |
| Upwards | `rdfs:subClassOf` | `skos:broader` |
| Comes from | the infobox type (a gas, a person, a place…), mapped by DBpedia | the category links at the bottom of each Wikipedia page |
| Meaning | is a member of | is about, belongs under the topic |
| Inference | yes: CO₂ is also a `dbo:ChemicalSubstance` ([2.6](2-6-logical-inference-with-rdfs.html)) | no: CO₂ is not a "Climate change" |

Both charts show DBpedia as checked on 19 Dec 2026 (see "Watch out" for where the slides differ).

## Knowledge bases timeline
Slide 4:

| Year | Milestone |
| --- | --- |
| 2001 | Wikipedia |
| 2002 | OpenCyc |
| 2007 | DBpedia 1.0 (infobox extraction); YAGO and Freebase around 2007–2008 |
| 2010 | Google buys Metaweb, the company behind Freebase ★ |
| 2012 | Wikidata; Google Knowledge Graph |
| 2013 | DBpedia 3.9, after the DBpedia ontology and DBpedia Spotlight |
| 2014 | Google Knowledge Vault |
| later | Wikidata absorbs parts of DBpedia, Europeana and the Getty vocabularies |

## Try it yourself
Run these on [dbpedia.org/sparql](https://dbpedia.org/sparql). Which classes is carbon dioxide in?

```sparql
PREFIX dbr: <http://dbpedia.org/resource/>
SELECT DISTINCT ?type
WHERE { dbr:Carbon_dioxide a ?type }
```

On 19 Dec 2026 this gave `dbo:ChemicalCompound`, `dbo:ChemicalSubstance` and `owl:Thing`, plus types from other vocabularies (a Wikidata class, DOLCE, UMBEL).

Which Wikipedia categories?

```sparql
PREFIX dbr: <http://dbpedia.org/resource/>
PREFIX dct: <http://purl.org/dc/terms/>
SELECT ?category
WHERE { dbr:Carbon_dioxide dct:subject ?category }
```

16 categories, among them Greenhouse gases, Refrigerants, Coolants and E-number additives.

## Watch out
- **Class names are CamelCase.** Slide 10 writes `dbo:Chemical_compound` and `dbo:Chemical_substance`; the real classes are `dbo:ChemicalCompound` and `dbo:ChemicalSubstance` (checked). Underscores belong to `dbr:` names, which copy Wikipedia titles
- **Prefix typos:** slide 11 defines `dct: <http://purl.org/dc/terms/subject>`; it should end at `terms/`, or `dct:subject` would expand to `…/terms/subjectsubject`. Slide 10's `rdfs` is missing its colon
- **`skos:broader` is not `rdfs:subClassOf`:** categories are topics, not classes, so a reasoner draws no conclusions from them
- **The data moves:** slide 11's chain has `dbc:Global_warming` between Greenhouse gases and Climate change. On 19 Dec 2026, `dbc:Greenhouse_gases` pointed to `dbc:Climate_change` directly, and the Global warming category had no broader links. The numbers above are a January 2020 snapshot
- **Audio vs slide:** the audio says "almost 6 million things, almost 5 million classified"; slide 5 says 6.6 and 5.5 million. Follow the slide
- **`dbp:` or `dbo:`?** Both exist for the director (checked: `dbp:director` and `dbo:director` both give Davis Guggenheim). Prefer `dbo:`: it is the same across articles, while `dbp:` copies whatever key each infobox happened to use

> **My view:** DBpedia is Wikipedia read by a machine. Before writing a query, open the `/page/` of one example you know and copy the property names from there.

## From the lecture
- Wikipedia infoboxes already say what kind of thing a page is about (a gas, a person, a place, a creative work, an event), and DBpedia maps that onto its ontology
- `skos:broader` is "close to subclass of", but looser: it only says one topic is wider than another
- The DBpedia ontology is shallow: CO₂ reaches `owl:Thing` in three steps
- Next: Excursion 3, the Wikidata knowledge graph

## Sources
Knowledge Graphs (openHPI 2020), Excursion 2: DBpedia Knowledge Graph (slides and video; the video shows the same slides), Prof. Harald Sack and Dr. Mehwish Alam · [DBpedia SPARQL endpoint](https://dbpedia.org/sparql) (queries run 19 Dec 2026) · [DBpedia: Carbon dioxide](https://dbpedia.org/page/Carbon_dioxide)
