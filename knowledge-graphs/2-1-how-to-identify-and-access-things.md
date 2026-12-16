---
layout: note
title: "2.1 How to identify and access things"
area: knowledge-graphs
section: "Lecture 2 · Basic semantic technologies"
order: 1
seq: 21
summary: "Give anything a URI, keep the thing apart from its description, and let HTTP content negotiation serve a web page to people and RDF to machines from that one URI."
reviewed: 2026-12-16
---

<div class="figure" markdown="0">
<svg viewBox="0 0 640 282" role="img" aria-label="HTTP content negotiation: one DBpedia URI for the Earth returns an HTML page or RDF data depending on the Accept header" style="width:100%;max-width:640px;font-family:Inter,system-ui,sans-serif">
<defs><marker id="mN" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0 0L10 5L0 10z" fill="#534AB7"/></marker></defs>
<rect x="150" y="12" width="340" height="52" rx="9" fill="#534AB7" stroke="#534AB7"/><text x="320" y="35" text-anchor="middle" font-size="15" font-family="ui-monospace,SFMono-Regular,Menlo,monospace" fill="#fff">dbpedia.org/resource/Earth</text><text x="320" y="55" text-anchor="middle" font-size="13" fill="#EEEDFE">one URI for the Earth itself (designatum)</text>
<path d="M290 66 C 290 82, 160 76, 160 88" fill="none" stroke="#534AB7" stroke-width="1.5" marker-end="url(#mN)"/>
<path d="M350 66 C 350 82, 480 76, 480 88" fill="none" stroke="#534AB7" stroke-width="1.5" marker-end="url(#mN)"/>
<rect x="10" y="92" width="300" height="40" rx="9" fill="#F1EFE8" stroke="#B4B2A9"/><text x="160" y="117" text-anchor="middle" font-size="13" font-family="ui-monospace,SFMono-Regular,Menlo,monospace" fill="#444441">GET · Accept: text/html</text>
<rect x="330" y="92" width="300" height="40" rx="9" fill="#F1EFE8" stroke="#B4B2A9"/><text x="480" y="117" text-anchor="middle" font-size="13" font-family="ui-monospace,SFMono-Regular,Menlo,monospace" fill="#444441">GET · Accept: application/rdf+xml</text>
<path d="M160 134 V152" stroke="#534AB7" stroke-width="1.5" marker-end="url(#mN)"/><path d="M480 134 V152" stroke="#534AB7" stroke-width="1.5" marker-end="url(#mN)"/>
<rect x="10" y="156" width="300" height="46" rx="9" fill="#FCEBEB" stroke="#A32D2D"/><text x="160" y="175" text-anchor="middle" font-size="13" font-weight="600" fill="#A32D2D">303 See Other</text><text x="160" y="194" text-anchor="middle" font-size="13" font-family="ui-monospace,SFMono-Regular,Menlo,monospace" fill="#444441">→ dbpedia.org/page/Earth</text>
<rect x="330" y="156" width="300" height="46" rx="9" fill="#FCEBEB" stroke="#A32D2D"/><text x="480" y="175" text-anchor="middle" font-size="13" font-weight="600" fill="#A32D2D">303 See Other</text><text x="480" y="194" text-anchor="middle" font-size="13" font-family="ui-monospace,SFMono-Regular,Menlo,monospace" fill="#444441">→ dbpedia.org/data/Earth</text>
<path d="M160 204 V222" stroke="#534AB7" stroke-width="1.5" marker-end="url(#mN)"/><path d="M480 204 V222" stroke="#534AB7" stroke-width="1.5" marker-end="url(#mN)"/>
<rect x="10" y="226" width="300" height="46" rx="9" fill="#E6F1FB" stroke="#378ADD"/><text x="160" y="246" text-anchor="middle" font-size="15" font-weight="600" fill="#0C447C">HTML page, for people</text><text x="160" y="264" text-anchor="middle" font-size="13" fill="#378ADD">a designator: it describes the Earth</text>
<rect x="330" y="226" width="300" height="46" rx="9" fill="#EEEDFE" stroke="#7F77DD"/><text x="480" y="246" text-anchor="middle" font-size="15" font-weight="600" fill="#26215C">RDF data, for machines</text><text x="480" y="264" text-anchor="middle" font-size="13" fill="#3C3489">a designator too, machine-readable</text>
</svg>
</div>

## Key points
- A **URI** can name anything: a web page, a person, the Earth
- URLs identify what exists on the Web; URIs identify on the Web what exists
- Keep the thing (**designatum**) apart from its description (**designator**)
- Put new URIs in **your own namespace**, to avoid clashes
- **HTTP content negotiation** serves HTML to people and RDF to machines

## A name for anything
A **URI** (Uniform Resource Identifier, RFC 3986) is a simple, extensible scheme for naming abstract or physical resources with a worldwide unique name. A **resource** is anything with a clear identity: a web page, a book, a place, a person, a relation, an idea. The idea is already familiar from URLs on the Web, ISBN and ISSN for books and journals, and DOIs for digital objects.

| | URL | URI |
| --- | --- | --- |
| Identifies | what exists **on the Web**: pages, files | **anything** that exists, named on the Web |
| Example | `https://www.mywebsite.org/` | `https://fiz-karlsruhe.de/harald_foaf.rdf#me` (a person) |

## The thing and its description
The slide's apple says *Ceci n'est pas une pomme*, a nod to Magritte: a picture of an apple is not an apple. People happily take a symbol for the real thing (the [meaning triangle](1-2-how-to-represent-knowledge.html) from 1.2). A machine must link the two, yet know they are different.

| Term | What it is | Earth example |
| --- | --- | --- |
| Designatum | the thing itself | the planet Earth |
| Designator | what describes it | the Wikipedia page about Earth |
| Representation | the data actually sent | an HTML file (`Content-type: text/html`) |
| URI | the name | `http://en.wikipedia.org/wiki/Earth` |

Using the Wikipedia address for the Earth itself is "not really proper": it names the page, not the planet.

## When no URI exists yet
- Define one yourself, in **your own namespace** (your own domain), so it can't clash with others
- Give the thing and its documentation **separate URIs**
- Connect them with **content negotiation** (the usual way) or a `#` **fragment** such as `page.html#thing` (less common)

## Try it yourself

```bash
curl -L -H "Accept: text/html" http://dbpedia.org/resource/Earth
curl -L -H "Accept: application/rdf+xml" http://dbpedia.org/resource/Earth
```

`-H` sets the Accept header and `-L` follows the redirects. Checked on 16 Dec 2026: DBpedia first redirects to `https`, then answers 303 See Other with `/page/Earth` for HTML and `/data/Earth.xml` for RDF.

> **My view:** Content negotiation is what makes Linked Data practical: the same link works for a person in a browser and for a program.

## From the lecture
- Identifying things sounds easy, but for a computer scientist it is "really a philosophical question"
- The browser doesn't show you the HTML; it shows the page the HTML defines (its **presentation**)
- **DBpedia** is a large knowledge base of general knowledge drawn from Wikipedia; it and Wikidata come back later in the course
- **RDF/XML** is the XML way of writing RDF, which is what the second `curl` command gets back
- URIs, HTTP and RDF together form the Web of Data; 2.2 moves on to representing simple facts with RDF

## Sources
Knowledge Graphs (openHPI 2020), Lecture 2.1 (slides and video), Prof. Harald Sack and Dr. Mehwish Alam · [RFC 3986](https://www.rfc-editor.org/rfc/rfc3986), Uniform Resource Identifier: Generic Syntax · Ogden and Richards, *The Meaning of Meaning*, 1923 · URL vs URI slide after Fabien Gandon · *Ceci n'est pas une pomme*, Johannes Osterhoff
