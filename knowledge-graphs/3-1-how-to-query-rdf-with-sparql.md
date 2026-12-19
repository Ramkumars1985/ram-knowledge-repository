---
layout: note
title: "3.1 How to query RDF(S) with SPARQL"
area: knowledge-graphs
section: "Lecture 3 · Querying RDF with SPARQL"
order: 1
seq: 31
summary: "SPARQL finds data by pattern: write a triple in Turtle, put ?variables where the unknowns are, and the endpoint returns every match as a table."
reviewed: 2026-12-19
---

<div class="figure" markdown="0">
<svg viewBox="0 0 640 410" role="img" aria-label="Graph pattern matching. The pattern ?book dbo:author ?author has a variable as subject, dbo:author as predicate and a variable as object. In a graph of three books it matches the three red dbo:author edges and ignores the gray releaseDate edge. The result is a table with one row per match." style="width:100%;max-width:640px;font-family:Inter,system-ui,sans-serif">
<defs><marker id="m31p" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0 0L10 5L0 10z" fill="#534AB7"/></marker><marker id="m31r" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0 0L10 5L0 10z" fill="#A32D2D"/></marker><marker id="m31g" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0 0L10 5L0 10z" fill="#B4B2A9"/></marker></defs>
<rect x="8" y="8" width="624" height="72" rx="8" fill="#F1EFE8"/>
<text x="24" y="34" font-size="13" font-weight="600" fill="#444441">Triple pattern</text><text x="24" y="52" font-size="12" fill="#5F5E5A">= Turtle + variables</text>
<rect x="170" y="20" width="100" height="28" rx="6" fill="#FCEBEB" stroke="#A32D2D"/><text x="220" y="39" text-anchor="middle" font-size="13" font-weight="700" font-family="ui-monospace,SFMono-Regular,Menlo,monospace" fill="#A32D2D">?book</text>
<path d="M272 34 H386" stroke="#534AB7" stroke-width="1.6" marker-end="url(#m31p)"/><text x="329" y="28" text-anchor="middle" font-size="12" font-weight="700" font-family="ui-monospace,SFMono-Regular,Menlo,monospace" fill="#3C3489">dbo:author</text>
<rect x="390" y="20" width="100" height="28" rx="6" fill="#FCEBEB" stroke="#A32D2D"/><text x="440" y="39" text-anchor="middle" font-size="13" font-weight="700" font-family="ui-monospace,SFMono-Regular,Menlo,monospace" fill="#A32D2D">?author</text>
<text x="498" y="39" font-size="13" font-family="ui-monospace,SFMono-Regular,Menlo,monospace" fill="#444441">.</text>
<text x="220" y="68" text-anchor="middle" font-size="11" fill="#888780">subject</text><text x="329" y="68" text-anchor="middle" font-size="11" fill="#888780">predicate (= property)</text><text x="440" y="68" text-anchor="middle" font-size="11" fill="#888780">object</text>
<text x="528" y="34" font-size="11" fill="#5F5E5A">?name = a variable,</text><text x="528" y="50" font-size="11" fill="#5F5E5A">filled by the match</text>
<text x="16" y="102" font-size="12" fill="#5F5E5A">Data graph (dbr: prefix dropped): every <tspan fill="#A32D2D" font-weight="600">dbo:author</tspan> edge matches; other edges are ignored</text>
<g font-size="11" font-family="ui-monospace,SFMono-Regular,Menlo,monospace">
<rect x="16" y="112" width="200" height="24" rx="6" fill="#EEEDFE" stroke="#7F77DD"/><text x="116" y="128" text-anchor="middle" fill="#26215C">Nineteen_Eighty-Four</text>
<rect x="16" y="158" width="200" height="24" rx="6" fill="#EEEDFE" stroke="#7F77DD"/><text x="116" y="174" text-anchor="middle" fill="#26215C">An_Inconvenient_Truth_(book)</text>
<rect x="16" y="204" width="200" height="24" rx="6" fill="#EEEDFE" stroke="#7F77DD"/><text x="116" y="220" text-anchor="middle" fill="#26215C">Make_Room!_Make_Room!</text>
<rect x="320" y="112" width="132" height="24" rx="6" fill="#EEEDFE" stroke="#7F77DD"/><text x="386" y="128" text-anchor="middle" fill="#26215C">George_Orwell</text>
<rect x="320" y="158" width="132" height="24" rx="6" fill="#EEEDFE" stroke="#7F77DD"/><text x="386" y="174" text-anchor="middle" fill="#26215C">Al_Gore</text>
<rect x="320" y="204" width="132" height="24" rx="6" fill="#EEEDFE" stroke="#7F77DD"/><text x="386" y="220" text-anchor="middle" fill="#26215C">Harry_Harrison</text>
<rect x="86" y="252" width="60" height="22" rx="6" fill="#F1EFE8" stroke="#B4B2A9"/><text x="116" y="267" text-anchor="middle" fill="#5F5E5A">1966</text>
</g>
<path d="M218 124 H316" stroke="#A32D2D" stroke-width="1.8" marker-end="url(#m31r)"/>
<path d="M218 170 H316" stroke="#A32D2D" stroke-width="1.8" marker-end="url(#m31r)"/>
<path d="M218 216 H316" stroke="#A32D2D" stroke-width="1.8" marker-end="url(#m31r)"/>
<g font-size="10.5" font-family="ui-monospace,SFMono-Regular,Menlo,monospace" text-anchor="middle" fill="#A32D2D"><text x="267" y="119">dbo:author</text><text x="267" y="165">dbo:author</text><text x="267" y="211">dbo:author</text></g>
<path d="M116 230 V248" stroke="#B4B2A9" stroke-width="1.4" marker-end="url(#m31g)"/><text x="124" y="244" font-size="10.5" font-family="ui-monospace,SFMono-Regular,Menlo,monospace" fill="#888780">dbo:releaseDate</text>
<text x="156" y="267" font-size="11" fill="#5F5E5A">← different predicate, so no match</text>
<text x="16" y="302" font-size="13" font-weight="600" fill="#444441">Result: one row per match</text>
<rect x="120" y="312" width="460" height="22" fill="#EEEDFE"/>
<g font-size="12" font-weight="700" font-family="ui-monospace,SFMono-Regular,Menlo,monospace" fill="#26215C" text-anchor="middle"><text x="245" y="327">?book</text><text x="475" y="327">?author</text></g>
<g font-size="11.5" font-family="ui-monospace,SFMono-Regular,Menlo,monospace" fill="#444441"><text x="130" y="349">dbr:Nineteen_Eighty-Four</text><text x="380" y="349">dbr:George_Orwell</text><text x="130" y="371">dbr:An_Inconvenient_Truth_(book)</text><text x="380" y="371">dbr:Al_Gore</text><text x="130" y="393">dbr:Make_Room!_Make_Room!</text><text x="380" y="393">dbr:Harry_Harrison</text></g>
<path d="M120 334 H580 M120 356 H580 M120 378 H580 M120 400 H580 M370 312 V400 M120 312 V400 M580 312 V400 M120 312 H580" fill="none" stroke="#D3D1C7"/>
</svg>
</div>

Slides 12–13: a SPARQL query is a pattern, and the endpoint returns everything in the graph that fits it.

## Key points
- **SPARQL** = query language + HTTP protocol + results format (W3C, version 1.1, 2013)
- A **triple pattern** is a Turtle triple with `?variables` in any slot
- Patterns that share a variable are **joined**: same variable, same node
- `SELECT` picks the columns; the answer is a **table**
- `ORDER BY`, `LIMIT`, `OFFSET` shape the rows; `FILTER` removes rows

## How SPARQL works
A **client** sends a query over **HTTP** to a **SPARQL endpoint**, a server that holds RDF data. The endpoint matches the query against its graph and sends back a results table.

| Part of SPARQL | What it does | W3C spec (slide 5) |
| --- | --- | --- |
| Query language | patterns that traverse an RDF graph | SPARQL Query Language |
| Protocol | carries the query over HTTP | SPARQL Protocol for RDF |
| Results format | how the answer table comes back | SPARQL Query Results XML Format |

It looks like SQL on purpose, but SQL reads tables while SPARQL walks a graph. Practise at [dbpedia.org/sparql](https://dbpedia.org/sparql): paste a query and run it. The results can come back as HTML, XML, CSV, JSON and more.

## Triple pattern = Turtle + variables
Any of the three slots, subject, predicate (= property) or object, can be a variable. What you fix decides the question (books graph from the figure):

| Pattern (S P O) | Asks | Answer |
| --- | --- | --- |
| `?book dbo:author ?author .` | which book has which author? | 3 rows (figure) |
| `?book dbo:author dbr:Al_Gore .` | what did Al Gore write? | An Inconvenient Truth |
| `dbr:Nineteen_Eighty-Four dbo:author ?who .` | who wrote *Nineteen Eighty-Four*? | George Orwell |
| `dbr:Nineteen_Eighty-Four ?p ?o .` | everything about one book | all its edges, one per row |

## Joins: shared variables
The same variable in two patterns must be **the same node** (slide 14). The patterns are combined with AND:

```sparql
?book dbo:author ?author .
?book dbo:literaryGenre ?genre .
```

Only books with an author **and** a genre survive: 2 of the 3 in the figure's graph, since *An Inconvenient Truth* has no genre.

Chains walk further (slide 15). The object of one line is the subject of the next:

```sparql
dbr:Brave_New_World dbo:author ?author .
?author dbo:birthPlace ?birthplace .
?birthplace dbo:populationTotal ?population .
```

book → author → birthplace → population. If any link is missing, the whole row disappears (see "Watch out").

## Anatomy of a full query
Slides 16–17, searching DBpedia for writers and the titles of their notable works:

```sparql
PREFIX rdf:  <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
PREFIX dbo:  <http://dbpedia.org/ontology/>

SELECT ?author_name ?title
FROM <http://dbpedia.org>
WHERE {
  ?author rdf:type dbo:Writer .
  ?author rdfs:label ?author_name .
  ?author dbo:notableWork ?work .
  ?work rdfs:label ?title .
}
ORDER BY ASC(?author_name)
LIMIT 100
OFFSET 10
```

| Clause | Does | Remember |
| --- | --- | --- |
| `PREFIX` | short names for namespaces | like Turtle's `@prefix`, but no `@` and no final dot |
| `SELECT` | the output columns | `SELECT *` gives every variable |
| `FROM` | which graph to query | optional: leave it out to use the endpoint's default graph |
| `WHERE { }` | the graph pattern to match | Turtle + variables; `a` works for `rdf:type` here too |
| `ORDER BY ASC(…)` / `DESC(…)` | sorts the rows | ascending is the default |
| `LIMIT n` | at most n rows | |
| `OFFSET n` | skips the first n rows | `OFFSET 10` starts at row 11 |

ORDER BY, LIMIT and OFFSET are the **solution sequence modifiers**. They come after the closing `}`.

## FILTER: keep only some rows
A `FILTER` inside `WHERE` throws away rows whose test is false. Slide 18 keeps works with more than 500 pages:

```sparql
?work dbo:numberOfPages ?pages .
FILTER (?pages > 500)
```

Slide 20 keeps English labels only:

```sparql
?author rdfs:label ?author_name .
FILTER (LANG(?author_name) = "en")
```

Operators you can use in a filter (slide 19):

| Operator | Returns | Use |
| --- | --- | --- |
| `!A` | true/false | negate a test |
| `+A`, `-A` | number | sign of a number |
| `BOUND(?x)` | true/false | does `?x` have a value? |
| `isURI(A)`, `isBLANK(A)`, `isLITERAL(A)` | true/false | what kind of RDF term is it? |
| `STR(A)` | plain string | text of a literal or URI |
| `LANG(A)` | language tag, e.g. `"en"` | pick one language |
| `DATATYPE(A)` | datatype URI, e.g. `xsd:integer` | check a literal's type |

## Try it yourself ★
Slide 7's graph, cut down to three books, as `books.ttl`:

```turtle
@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .
@prefix dbo:  <http://dbpedia.org/ontology/> .
@prefix dbr:  <http://dbpedia.org/resource/> .

dbr:Nineteen_Eighty-Four a dbo:Book ;
    rdfs:label "Nineteen Eighty-Four"@en ;
    dbo:author dbr:George_Orwell ;
    dbo:literaryGenre dbr:Dystopia ;
    dbo:releaseDate 1949 .

<http://dbpedia.org/resource/An_Inconvenient_Truth_(book)> a dbo:Book ;
    rdfs:label "An Inconvenient Truth"@en ;
    dbo:author dbr:Al_Gore ;
    dbo:releaseDate 2006 .

<http://dbpedia.org/resource/Make_Room!_Make_Room!> a dbo:Book ;
    rdfs:label "Make Room! Make Room!"@en ;
    dbo:author dbr:Harry_Harrison ;
    dbo:literaryGenre dbr:Dystopia ;
    dbo:releaseDate 1966 .

dbr:George_Orwell  a dbo:Person ; rdfs:label "George Orwell"@en .
dbr:Al_Gore        a dbo:Person ; rdfs:label "Al Gore"@en .
dbr:Harry_Harrison a dbo:Person ; rdfs:label "Harry Harrison"@en .
```

Titles with `(` or `!` are written as full `<…>` URIs: as `dbr:` names they would need a backslash before each of those characters.

Run slide 11's query on it (Python):

```python
# pip install rdflib
import rdflib

g = rdflib.Graph().parse("books.ttl")
q = """
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
PREFIX dbo:  <http://dbpedia.org/ontology/>
SELECT ?title ?name ?date
WHERE {
  ?book   dbo:author      ?author ;
          rdfs:label      ?title ;
          dbo:releaseDate ?date .
  ?author rdfs:label      ?name .
}
ORDER BY ?date
"""
for row in g.query(q):
    print(row.title, "|", row.name, "|", row.date)
```

Output (checked by running it):

```text
Nineteen Eighty-Four | George Orwell | 1949
Make Room! Make Room! | Harry Harrison | 1966
An Inconvenient Truth | Al Gore | 2006
```

That is slide 11's results table. `;` repeats the subject, just as in Turtle. Swap the `WHERE` block for any pattern from the tables above to try it.

## In the video: live demo ★
Each query slide has a "query SPARQL endpoint" link (bottom right) that opens the query on DBpedia, ready to run. Prof. Sack runs four of them; the PDF doesn't show the results:
- **Slide 16:** one writer, Abbie Hoffman, comes back once per language: English, German, Spanish, French, Italian, Japanese, Dutch… The same happens to the titles. Labels exist in many languages, so restrict to one
- **Slide 17:** names sorted A→Z (Aaron McGruder before Abbie Hoffman), starting after the first 10 rows
- **Slide 18:** Victor Hugo, *The Hunchback of Notre-Dame*, 940 pages, again once for every language of both labels. The page count comes back typed as `xsd:positiveInteger`
- **Slide 20:** a much shorter list, English only, such as Paul Hawken, Bjørn Lomborg and Nicky Hager

Rerun on 19 Dec 2026, slide 20 gives different books (*The Overstory* by Richard Powers, *Where the Crawdads Sing* by Delia Owens): DBpedia changes as Wikipedia does.

## Watch out
- **`FROM <http://dbpedia.org/>` now returns nothing.** Checked 19 Dec 2026: with the trailing slash, the queries on slides 16–20 give 0 rows. With `FROM <http://dbpedia.org>` (no slash), or no `FROM` at all, they work. That is why the version above has no slash
- **Duplicate rows:** even with English-only labels, DBpedia returned each row three times. `SELECT DISTINCT` removes repeats
- **1948 or 1949?** Slides 11 and 13 date *Nineteen Eighty-Four* 1948; it was published in June 1949, as slide 7 says (DBpedia: `dbo:publicationDate 1949-06-08`)
- **Typos in the slide graphs:** slide 7 has `rdfs:type` (should be `rdf:type`); slide 13 has `rdf:label` (should be `rdfs:label`) and `dbr:Nineteen Eighty-Four` with a space, which a URI can't contain. Slide 7 mixes `dbo:Dystopian` and `dbr:Dystopian`: a genre is a thing, so `dbr:`, and DBpedia calls it `dbr:Dystopia`
- **OFFSET counts skipped rows:** `OFFSET 10` starts at row 11 (the audio says "line 10 to 110"). Without `ORDER BY`, the row order, and so each page, can change between runs
- **One missing link kills the row:** slide 15's Brave New World query returned 0 rows on 19 Dec 2026, because DBpedia had no `dbo:author` link for the book. Starting from `dbr:Aldous_Huxley` works: born in Godalming, population 21,804

> **My view:** A SPARQL query is a Turtle triple with holes in it. Write the triple you wish existed, put a `?variable` in each hole, and the endpoint fills them in.

## From the lecture
- SPARQL is "really a query language for graph traversal": it walks the RDF graph along the patterns
- `FROM` matters when an endpoint holds several graphs and you combine their results; with one default graph you can leave it out
- How do you know names like `dbo:notableWork`? You get to know the knowledge graph first: Excursion 2 (DBpedia) and Excursion 3 (Wikidata)
- Next: Excursion 2, the DBpedia knowledge graph

## Sources
Knowledge Graphs (openHPI 2020), Lecture 3.1 (slides and video; the video adds the live endpoint demo above), Prof. Harald Sack and Dr. Mehwish Alam · [SPARQL 1.1 Query Language](https://www.w3.org/TR/sparql11-query/), W3C · [DBpedia SPARQL endpoint](https://dbpedia.org/sparql) (slide queries rerun 19 Dec 2026)
