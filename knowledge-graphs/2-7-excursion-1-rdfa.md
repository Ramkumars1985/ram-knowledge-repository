---
layout: note
title: "Excursion 1 · RDFa: RDF on the web"
area: knowledge-graphs
section: "Lecture 2 · Basic semantic technologies"
order: 7
seq: 27
summary: "RDFa (RDF in attributes) hides triples inside an ordinary web page: vocab, typeof, property, resource and prefix mark up the HTML people already read, and a parser reads the triples back out."
reviewed: 2026-12-17
---

<div class="figure" markdown="0">
<svg viewBox="0 0 640 382" role="img" aria-label="An HTML paragraph marked up with RDFa and the triples a parser extracts: #harald is a foaf:Person with foaf:name Harald Sack, foaf:phone 1-800-555-0527 and foaf:img pointing to a photo URL. resource gives the subject, typeof the class, property the predicate, element text a literal object, src a URI object." style="width:100%;max-width:640px;font-family:Inter,system-ui,sans-serif">
<defs><marker id="mP7" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0 0L10 5L0 10z" fill="#534AB7"/></marker></defs>
<rect x="8" y="8" width="624" height="148" rx="8" fill="#F1EFE8"/>
<g font-size="12" font-family="ui-monospace,SFMono-Regular,Menlo,monospace" fill="#444441">
<text x="22" y="32">&lt;p vocab="<tspan fill="#5F5E5A">http://xmlns.com/foaf/0.1/</tspan>"</text>
<text x="43.6" y="50">resource="<tspan fill="#0C447C" font-weight="700">#harald</tspan>" typeof="<tspan fill="#A32D2D" font-weight="700">Person</tspan>"&gt;</text>
<text x="36.4" y="68">My name is &lt;span property="<tspan fill="#3C3489" font-weight="700">name</tspan>"&gt;<tspan fill="#26215C" font-weight="700">Harald Sack</tspan>&lt;/span&gt;</text>
<text x="36.4" y="86">and you can give me a ring via</text>
<text x="36.4" y="104">&lt;span property="<tspan fill="#3C3489" font-weight="700">phone</tspan>"&gt;<tspan fill="#26215C" font-weight="700">1-800-555-0527</tspan>&lt;/span&gt;.</text>
<text x="36.4" y="122">&lt;img property="<tspan fill="#3C3489" font-weight="700">img</tspan>" src="<tspan fill="#0C447C" font-weight="700">http://fiz-karlsruhe.de/images/harald.jpg</tspan>" /&gt;</text>
<text x="22" y="140">&lt;/p&gt;</text>
</g>
<g font-size="11" fill="#5F5E5A">
<text x="424" y="32"><tspan font-weight="700">vocab</tspan>: the vocabulary (FOAF)</text>
<text x="424" y="50"><tspan font-weight="700" fill="#0C447C">resource</tspan>: subject · <tspan font-weight="700" fill="#A32D2D">typeof</tspan>: class</text>
<text x="424" y="68"><tspan font-weight="700" fill="#3C3489">property</tspan>: predicate (= property)</text>
<text x="424" y="104"><tspan font-weight="700" fill="#26215C">element text</tspan>: literal object</text>
<text x="424" y="140"><tspan font-weight="700" fill="#0C447C">src</tspan> or <tspan font-weight="700" fill="#0C447C">href</tspan>: URI object</text>
</g>
<text x="320" y="176" text-anchor="middle" font-size="12" fill="#888780">↓ an RDFa parser reads out these triples</text>
<text x="80" y="195" text-anchor="middle" font-size="12" fill="#888780">subject</text><text x="309" y="195" text-anchor="middle" font-size="12" fill="#888780">predicate <tspan fill="#3C3489" font-weight="600">= property</tspan></text><text x="526" y="195" text-anchor="middle" font-size="12" fill="#888780">object</text>
<path d="M140 289 H200 V220 H418" fill="none" stroke="#534AB7" stroke-width="1.5" marker-end="url(#mP7)"/>
<path d="M140 289 H200 V266 H418" fill="none" stroke="#534AB7" stroke-width="1.5" marker-end="url(#mP7)"/>
<path d="M140 289 H200 V312 H418" fill="none" stroke="#534AB7" stroke-width="1.5" marker-end="url(#mP7)"/>
<path d="M140 289 H200 V358 H418" fill="none" stroke="#534AB7" stroke-width="1.5" marker-end="url(#mP7)"/>
<g font-size="11" font-family="ui-monospace,SFMono-Regular,Menlo,monospace" fill="#3C3489" text-anchor="middle">
<text x="309" y="215">rdf:type</text><text x="309" y="261">foaf:name</text><text x="309" y="307">foaf:phone</text><text x="309" y="353">foaf:img</text>
</g>
<rect x="20" y="275" width="120" height="28" rx="8" fill="#E6F1FB" stroke="#378ADD"/><text x="80" y="294" text-anchor="middle" font-size="12" font-weight="700" font-family="ui-monospace,SFMono-Regular,Menlo,monospace" fill="#0C447C">&lt;#harald&gt;</text>
<text x="80" y="320" text-anchor="middle" font-size="10" fill="#888780">= page URL + #harald</text>
<rect x="420" y="206" width="212" height="28" rx="4" fill="#F1EFE8" stroke="#B4B2A9"/><text x="526" y="225" text-anchor="middle" font-size="12" font-family="ui-monospace,SFMono-Regular,Menlo,monospace" fill="#444441">foaf:Person</text>
<rect x="420" y="252" width="212" height="28" rx="4" fill="#F1EFE8" stroke="#B4B2A9"/><text x="526" y="271" text-anchor="middle" font-size="12" font-family="ui-monospace,SFMono-Regular,Menlo,monospace" fill="#444441">"Harald Sack"</text>
<rect x="420" y="298" width="212" height="28" rx="4" fill="#F1EFE8" stroke="#B4B2A9"/><text x="526" y="317" text-anchor="middle" font-size="12" font-family="ui-monospace,SFMono-Regular,Menlo,monospace" fill="#444441">"1-800-555-0527"</text>
<rect x="420" y="344" width="212" height="28" rx="8" fill="#E6F1FB" stroke="#378ADD"/><text x="526" y="363" text-anchor="middle" font-size="12" font-family="ui-monospace,SFMono-Regular,Menlo,monospace" fill="#0C447C">&lt;…/images/harald.jpg&gt;</text>
</svg>
</div>

People see a normal sentence; machines see four triples. This is the lecture's slide 14, and the parser output was checked with pyRdfa.

## Key points
- **RDFa** = RDF in attributes: triples tucked inside an ordinary web page
- Five new attributes (RDFa Lite): `vocab`, `typeof`, `property`, `resource`, `prefix`
- Existing `href` and `src` (and `content`) supply the objects
- Object is a literal (element text or `content`) or a resource (`href`, `resource`)
- Found on about half of all websites in 2020, mostly as Facebook's Open Graph

## What RDFa is
RDFa (Resource Description Framework in Attributes) is a W3C specification for embedding RDF triples directly inside existing HTML, XHTML or XML tags. It reuses standard attributes (`href`, `src`, `content`) and adds a few new ones (`vocab`, `typeof`, `property`, `resource`, `prefix`).

Why it's needed: the web is written in HTML, and HTML and RDF aren't directly compatible. RDFa lets one page serve both readers. On the technology stack it sits on the formats layer, next to RDF/XML and Turtle.

## Three ways to put data into HTML

| Way | How it marks data | Vocabulary | Notes |
| --- | --- | --- | --- |
| Microformats | `class` names, e.g. `class="vcard"` | fixed, one per format (hCard …) | from 2005; "more or less old-fashioned" today |
| RDFa | `vocab`, `typeof`, `property` … | any RDF vocabulary | W3C: 1.0 in 2008, 1.1 in 2012 |
| HTML5 Microdata | `itemscope`, `itemtype`, `itemprop` ★ | usually schema.org | |
| JSON-LD ★ | a `<script type="application/ld+json">` block | any, usually schema.org | Google's recommended format; JSON-LD came up in [2.3](2-3-rdf-turtle-serialization.html) |

★ Not in the lecture.

## Microformats in 30 seconds
Microformats use `class` names on `<span>` and `<div>` tags. hCard, for business cards, is the best known:

```html
<div class="vcard">
  <span class="fn">Joe Blow</span>
  <span class="title">Senior Manager</span>
  <span class="org">The Example Company</span>
  Tel. <span class="tel">604-555-1234</span>
</div>
```

- **Good:** designed for humans first and machines second; easy to extract, and convertible to RDF with an XSLT stylesheet
- **Bad:** every new microformat needs community agreement and a new XSLT stylesheet
- **Bad:** several microformats in one page get complex fast, and they can clash with `class` names already used for styling

RDFa avoids all of this by embedding plain RDF, so any vocabulary works without new agreements.

## RDFa Lite: five attributes

| Attribute | What it does | In the triple |
| --- | --- | --- |
| `vocab` | sets the default vocabulary for everything inside | expands short terms: `name` → `foaf:name` |
| `typeof` | says what kind of thing this is | `rdf:type` + the class |
| `resource` | gives the thing a URI (relative to the page) | the subject |
| `property` | names the property | the predicate |
| `prefix` | declares extra prefixes, as `@prefix` does in Turtle | lets you write `ov:preferredBeverage` |

The lecture builds the example one step at a time (slides 11–15). Here it is complete:

```html
<p vocab="http://xmlns.com/foaf/0.1/"
   prefix="ov: http://open.vocab.org/terms/"
   resource="#harald" typeof="Person">
  My name is <span property="name">Harald Sack</span>
  and you can give me a ring via
  <span property="phone">1-800-555-0527</span>.
  <img property="img" src="http://fiz-karlsruhe.de/images/harald.jpg" />
  My favorite beverage is
  <span property="ov:preferredBeverage">Espresso</span>.
</p>
```

1. `vocab`: pick a vocabulary, here FOAF (friend of a friend)
2. `typeof`: say what you're describing, a `Person`
3. `property`: add the values. The text inside the tag is the value; for `<img>`, the `src` URL is
4. `resource`: give it an identifier. `#harald` is added to the page's own URL. Without `resource`, the subject is a blank node (checked)
5. `prefix`: borrow terms from a second vocabulary

What a parser extracts, as Turtle, if the page lives at `http://example.org/page`:

```turtle
@base <http://example.org/page> .
@prefix foaf: <http://xmlns.com/foaf/0.1/> .
@prefix ov:   <http://open.vocab.org/terms/> .

<#harald> a foaf:Person ;
    foaf:name  "Harald Sack" ;
    foaf:phone "1-800-555-0527" ;
    foaf:img   <http://fiz-karlsruhe.de/images/harald.jpg> ;
    ov:preferredBeverage "Espresso" .
```

Parsers also add one bookkeeping triple saying the page uses FOAF (`rdfa:usesVocabulary`).

## Full RDFa 1.1: content and datatype
- **`content`** separates *content* from *presentation*. The browser shows `28.10.2012`, but the triple gets `2012-10-28`
- **`datatype`** adds an XML Schema type, e.g. `xsd:date` or `xsd:gYear` ([2.3](2-3-rdf-turtle-serialization.html))

Slides 16 and 17 combined, with the `<p>` swapped for a `<div>` (see "Watch out"):

```html
<div vocab="http://purl.org/dc/terms/">
  <h2 property="title">Syllabus SWT 2012/13</h2>
  <h3 property="creator" resource="#me">Harald</h3>
  Creation date:
  <span property="created" content="2012-10-28" datatype="xsd:date">28.10.2012</span>
</div>
```

```turtle
@base <http://example.org/page> .
@prefix dct: <http://purl.org/dc/terms/> .
@prefix xsd: <http://www.w3.org/2001/XMLSchema#> .

<> dct:title   "Syllabus SWT 2012/13" ;       # no resource or typeof: the subject is the page itself
   dct:creator <#me> ;
   dct:created "2012-10-28"^^xsd:date .
```

## Literal or resource? Where each part comes from

| The object is … | Subject from | Predicate from | Object from |
| --- | --- | --- | --- |
| a literal | `resource` (or `about`) | `property` | `content`, or the element's text |
| a resource (URI) | `resource` (or `about`) | `property` (or `rel`) | `href`, `src` or `resource` |

`about` and `rel` exist only for compatibility with RDFa 1.0.

## Try it
- The W3C "RDFa 1.1 Distiller" on slide 19 is gone: the address now returns HTTP 410
- **[RDFa Play](https://rdfa.info/play/)** ★: paste HTML and see the triples in your browser
- **Python** ★, the parser used to check this note:

```python
# pip install pyRdfa3
from pyRdfa import pyRdfa

g = pyRdfa().graph_from_source("page.html")   # a file or a URL
print(g.serialize(format="turtle"))
```

## Who uses it
- **Slide 20 (W3Techs, January 2020):** RDFa was on about 45–50% of all websites
- **Of those:** 94.5% used **Open Graph**, Facebook's vocabulary for link previews, and 27.7% used generic RDFa. A site can use both
- **Open Graph is RDFa:** `<meta property="og:title" content="Greenhouse effect" />` in a page's `<head>` is an RDFa triple about the page (checked) ★
- **Why sites bother:** search engines and social networks read the data. The lecture links it to search ranking; Google itself describes structured data as help for understanding pages and for rich results, not as a ranking boost ★

## Watch out
- **No headings inside `<p>`.** HTML closes a `<p>` as soon as an `<h2>` or `<div>` starts, so the `vocab` on the `<p>` no longer applies. Slide 16 as written yields none of its three triples (checked); with `<div>` all three come out
- **Spaces count.** Slide 17's `<span …> 2012 </span>` gives `" 2012 "^^xsd:gYear`, spaces included. Write `>2012<`
- **`content` alone gives plain text,** not a date. Add `datatype="xsd:date"` to type it (checked)
- **FOAF wants phone numbers as `tel:` links:** `<a property="phone" href="tel:+1-800-555-0527">…</a>` makes the object a resource, via `href` (checked)
- **Slide 6's hCard** has broken closing tags: `</ span>` and `</s pan>`. Browsers read them as comments, so the spans never close
- **Dates:** RDFa Core and Lite 1.1 became Recommendations in June 2012. The HTML5 version, HTML+RDFa 1.1, followed in August 2013, so slide 9's "1.1 based on HTML5, June 2012" merges the two

> **My view:** RDFa's trick is one page for two readers. Learn the five Lite attributes and the literal-or-resource table, and any RDFa page becomes readable.

## From the lecture
- Excursions sit outside the core curriculum; they show the technology being applied
- The lecture uses RDFa Lite because it's enough to understand how embedding works
- `resource="#harald"` is the designator idea from [2.1](2-1-how-to-identify-and-access-things.html): the page URL plus `#harald` names the person, so others can link to him
- **Demo (audio only; no video was downloaded):** the lecturer fed a SciHi Blog article to the W3C distiller. The article was about Paul Ehrlich, from 14 March 2020, and the extracted triples typed hematology as a Thing and Leipzig as a Place
- Next: lecture 3, querying RDF with SPARQL

## Sources
Knowledge Graphs (openHPI 2020), Excursion 1 (slides and audio), Prof. Harald Sack and Dr. Mehwish Alam · [RDFa Lite 1.1](https://www.w3.org/TR/rdfa-lite/), W3C · [HTML+RDFa 1.1](https://www.w3.org/TR/html-rdfa/), W3C · [RDFa Play](https://rdfa.info/play/) · [The Open Graph protocol](https://ogp.me/)
