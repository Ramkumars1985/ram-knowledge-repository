---
layout: note
title: "3.5 RDF databases: how triples are stored"
area: knowledge-graphs
section: "Lecture 3 · Querying RDF with SPARQL"
order: 5
seq: 35
summary: "A triple store can sit on a relational database: SPARQL is translated to SQL. The table layout decides the speed: one triple table, property tables, one table per property, or six indexes (hexastore)."
reviewed: 2026-12-19
---

<div class="figure" markdown="0">
<svg viewBox="0 0 640 344" role="img" aria-label="Four ways to store RDF triples in tables. 1: one monolithic triple table with subject, property and object columns. 2: property tables, one row per subject and one column per property, with NULLs where a value is missing. 3: vertical partitioning, one two-column table per property. 4: a hexastore with six sorted indexes spo, sop, pso, pos, osp and ops." style="width:100%;max-width:640px;font-family:Inter,system-ui,sans-serif">
<rect x="8" y="8" width="308" height="160" rx="8" fill="#fff" stroke="#D3D1C7"/><rect x="324" y="8" width="308" height="160" rx="8" fill="#fff" stroke="#D3D1C7"/>
<rect x="8" y="176" width="308" height="160" rx="8" fill="#fff" stroke="#D3D1C7"/><rect x="324" y="176" width="308" height="160" rx="8" fill="#fff" stroke="#D3D1C7"/>
<g font-size="13" font-weight="700" fill="#26215C"><text x="20" y="28">1 · Monolithic triple table</text><text x="336" y="28">2 · Property tables</text><text x="20" y="196">3 · Vertically partitioned</text><text x="336" y="196">4 · Hexastore</text></g>
<g font-size="10.5" font-family="ui-monospace,SFMono-Regular,Menlo,monospace" fill="#444441">
<rect x="28" y="38" width="268" height="17" fill="#EEEDFE"/>
<g font-weight="700" fill="#26215C"><text x="36" y="51">S</text><text x="96" y="51">P</text><text x="206" y="51">O</text></g>
<text x="36" y="69">ID1</text><text x="96" y="69">type</text><text x="206" y="69">FullProfessor</text>
<text x="36" y="86">ID1</text><text x="96" y="86">teacherOf</text><text x="206" y="86">"AI"</text>
<text x="36" y="103">ID3</text><text x="96" y="103">type</text><text x="206" y="103">GradStudent</text>
<text x="36" y="120">ID3</text><text x="96" y="120">bachelorsFrom</text><text x="206" y="120">"Stanford"</text>
<path d="M28 38 H296 M28 55 H296 M28 72 H296 M28 89 H296 M28 106 H296 M28 123 H296 M88 38 V123 M198 38 V123 M28 38 V123 M296 38 V123" fill="none" stroke="#D3D1C7"/>
<rect x="340" y="38" width="276" height="17" fill="#EEEDFE"/>
<g font-weight="700" fill="#26215C"><text x="346" y="51">ID</text><text x="378" y="51">type</text><text x="478" y="51">mastersFrom</text><text x="562" y="51">worksFor</text></g>
<text x="346" y="69">ID1</text><text x="378" y="69">FullProfessor</text><text x="478" y="69">"Cambridge"</text><text x="562" y="69" fill="#A32D2D" font-weight="700">NULL</text>
<text x="346" y="86">ID2</text><text x="378" y="86">AssocProfessor</text><text x="478" y="86" fill="#A32D2D" font-weight="700">NULL</text><text x="562" y="86">"MIT"</text>
<path d="M340 38 H616 M340 55 H616 M340 72 H616 M340 89 H616 M372 38 V89 M472 38 V89 M556 38 V89 M340 38 V89 M616 38 V89" fill="none" stroke="#D3D1C7"/>
<text x="346" y="110" font-family="Inter,system-ui,sans-serif" font-size="11" fill="#5F5E5A">(one such table for professors,</text><text x="346" y="125" font-family="Inter,system-ui,sans-serif" font-size="11" fill="#5F5E5A">another for grad students)</text>
<g font-weight="700" fill="#26215C"><text x="20" y="214">type</text><text x="118" y="214">teacherOf</text><text x="216" y="214">bachelorsFrom</text></g>
<g font-size="10"><text x="24" y="232">ID1</text><text x="50" y="232">FullProf.</text><text x="24" y="249">ID3</text><text x="50" y="249">GradStud.</text>
<text x="122" y="232">ID1</text><text x="148" y="232">"AI"</text><text x="122" y="249">ID2</text><text x="148" y="249">"DataB."</text>
<text x="220" y="232">ID3</text><text x="246" y="232">"Stanford"</text><text x="220" y="249">ID4</text><text x="246" y="249">"Columbia"</text></g>
<path d="M20 220 H112 M20 237 H112 M20 254 H112 M20 220 V254 M46 220 V254 M112 220 V254 M118 220 H210 M118 237 H210 M118 254 H210 M118 220 V254 M144 220 V254 M210 220 V254 M216 220 H308 M216 237 H308 M216 254 H308 M216 220 V254 M242 220 V254 M308 220 V254" fill="none" stroke="#D3D1C7"/>
<text x="28" y="274" font-family="Inter,system-ui,sans-serif" font-size="11" fill="#5F5E5A">… one two-column table for every property</text>
</g>
<g font-size="12" font-weight="700" font-family="ui-monospace,SFMono-Regular,Menlo,monospace" text-anchor="middle" fill="#3C3489">
<rect x="344" y="208" width="80" height="24" rx="6" fill="#EEEDFE" stroke="#7F77DD"/><text x="384" y="224">spo</text>
<rect x="436" y="208" width="80" height="24" rx="6" fill="#EEEDFE" stroke="#7F77DD"/><text x="476" y="224">sop</text>
<rect x="528" y="208" width="80" height="24" rx="6" fill="#EEEDFE" stroke="#7F77DD"/><text x="568" y="224">pso</text>
<rect x="344" y="240" width="80" height="24" rx="6" fill="#EEEDFE" stroke="#7F77DD"/><text x="384" y="256">pos</text>
<rect x="436" y="240" width="80" height="24" rx="6" fill="#EEEDFE" stroke="#7F77DD"/><text x="476" y="256">osp</text>
<rect x="528" y="240" width="80" height="24" rx="6" fill="#EEEDFE" stroke="#7F77DD"/><text x="568" y="256">ops</text>
</g>
<text x="344" y="284" font-size="11" fill="#5F5E5A">spo: subject → sorted properties → sorted objects</text>
<g font-size="11"><text x="20" y="150" fill="#0F6E56">+ simple</text><text x="80" y="150" fill="#A32D2D">− many self-joins</text>
<text x="336" y="150" fill="#0F6E56">+ fewer joins</text><text x="420" y="150" fill="#A32D2D">− NULLs, multi-values hard</text>
<text x="20" y="318" fill="#0F6E56">+ no NULLs, reads less</text><text x="150" y="318" fill="#A32D2D">− costly inserts</text>
<text x="336" y="318" fill="#0F6E56">+ fast joins</text><text x="414" y="318" fill="#A32D2D">− up to 5× storage</text></g>
</svg>
</div>

The slides' university example (professors and grad students), in the four layouts. All use short IDs instead of full URIs.

## Key points
- RDF can be stored in a **relational database (RDBMS)**: triples are just rows
- A SPARQL query is translated to **SQL**, run, and the result translated back
- Four layouts: **triple table, property tables, vertical partitioning, hexastore**
- Each layout trades **joins** against **NULLs, inserts or storage**
- Real triple stores are **native**, **database-backed** or **hybrid**

## SPARQL on a relational database
Reuse 40 years of database research. Three steps for every query (slide 5):
1. Convert the SPARQL query to SQL, for the table layout in use
2. Let the RDBMS answer the SQL query
3. Turn the SQL result back into a SPARQL result

## Layout 1: one triple table
All triples in one table with three columns: subject, property, object. Easy, and it works for any number of properties, but a SPARQL query becomes **self-joins**: the table joined with itself once per extra triple pattern. Slide 8, the bachelor's universities of grad students:

```sparql
SELECT ?university WHERE {
  ?v rdf:type :GradStudent ;
     :bachelorsFrom ?university .
}
```

```sql
SELECT t2.o AS university
FROM triples AS t1, triples AS t2
WHERE t1.p = 'type' AND t1.o = 'GradStudent'
  AND t2.p = 'bachelorsFrom'
  AND t1.s = t2.s
```

Each triple pattern gets its own copy of the table (`t1`, `t2`). The shared variable `?v` becomes the join condition `t1.s = t2.s`. Its subject, predicate (= property) and object are just the columns `s`, `p`, `o`. Run on slide 7's 19 triples, it returns `Stanford` and `Columbia` (checked with SQLite).

Two refinements (slides 9–10):
- **ID-based storage:** a resource table maps every URI and literal to a number, and the triple table stores only numbers. Long URIs are stored once, which saves space and speeds up comparisons
- **Quad tables:** a fourth column `g` says which graph each triple belongs to, so one table holds many graphs (for provenance, versions, contexts)

Both still need the self-joins.

## The four layouts compared

| Layout | Idea | Pros | Cons |
| --- | --- | --- | --- |
| Triple table | one table: s, p, o | easy; any number of properties | many self-joins; needs good indexes |
| Property tables | one row per subject, one column per property, for groups of similar subjects | fewer joins; structured data is just a relational database | many NULLs; choosing the groups is hard; multi-valued properties are awkward |
| Vertically partitioned | one two-column table (s, o) per property | multi-valued properties; no NULLs; reads only the tables it needs; no grouping to choose | slow inserts; slow with many properties or with `?p` as a variable |
| Hexastore | six sorted indexes: spo, sop, pso, pos, osp, ops | fast joins in any direction | up to 5× more storage; slow once it no longer fits in memory |

Why a hexastore helps: every triple pattern has its unknowns at the end of one of the six orders. `dbr:X ?p ?o` reads the **spo** index from S, `?s dbo:author ?o` reads **pso** from P, and so on ★.

## Some triple stores (2020)

| Kind | Examples on slide 15 |
| --- | --- |
| Native RDF stores | Apache Jena TDB, AllegroGraph, GraphDB, Blazegraph |
| Database-backed | Apache Jena SDB, Oracle Spatial and Graph (RDF Semantic Graph) |
| Hybrid | OpenLink Virtuoso, Sesame (now Eclipse RDF4J) |

W3C keeps a longer list: [Category: Triple Store](https://www.w3.org/2001/sw/wiki/Category:Triple_Store). DBpedia's endpoint from 3.1 runs on Virtuoso.

## Try it yourself ★
Slide 8's translation, run in Python's built-in SQLite:

```python
import sqlite3

db = sqlite3.connect(":memory:")
db.execute("CREATE TABLE triples (s TEXT, p TEXT, o TEXT)")
db.executemany("INSERT INTO triples VALUES (?, ?, ?)", [
    ("ID1", "type", "FullProfessor"), ("ID1", "bachelorsFrom", "MIT"),
    ("ID2", "type", "AssocProfessor"), ("ID2", "bachelorsFrom", "Yale"),
    ("ID3", "type", "GradStudent"), ("ID3", "bachelorsFrom", "Stanford"),
    ("ID4", "type", "GradStudent"), ("ID4", "bachelorsFrom", "Columbia"),
])
rows = db.execute("""
    SELECT t2.o AS university
    FROM triples AS t1, triples AS t2
    WHERE t1.p = 'type' AND t1.o = 'GradStudent'
      AND t2.p = 'bachelorsFrom' AND t1.s = t2.s
""").fetchall()
print(rows)   # [('Stanford',), ('Columbia',)]
```

The professors' universities (MIT, Yale) drop out because `t1` only keeps grad students.

## Watch out
- **Spelling in the data:** slides 7–8 write `bachelorFrom` for ID1 but `bachelorsFrom` everywhere else. In SQL, `t2.p = 'bachelorsFrom'` would silently miss that row. Property names must match exactly, just like URIs
- **Slide 12** shows the `bachelorsFrom` table twice; the slide data has 9 distinct properties, so 9 tables
- **Slide 9's triple table** uses IDs 10–16 that the resource table doesn't list: the slide shows only part of it
- **"5 times more storage"** for a hexastore: every triple is indexed six ways. Shared object lists keep it to about five times, not six (slide 13)

> **My view:** There is no best layout, only a best layout for your queries. A hexastore buys speed with memory; vertical partitioning is fast until `?p` becomes a variable.

## From the lecture
- The more complex the SPARQL query, the more self-joins in the SQL, and the bigger the efficiency problems
- Property tables are a kind of clustering: a professor with two affiliations needs two rows, one full of NULLs or redundant data
- Vertical partitioning: a triple with a brand-new property needs a whole new table
- Hexastores on huge graphs like all of DBpedia or Wikidata: once joins need the disk, "everything slows down dramatically"
- Next: 3.6, SPARQL is more than a query language

## Sources
Knowledge Graphs (openHPI 2020), Lecture 3.5 (slides and video; the video shows the same slides), Prof. Harald Sack and Dr. Mehwish Alam · [W3C list of triple stores](https://www.w3.org/2001/sw/wiki/Category:Triple_Store)
