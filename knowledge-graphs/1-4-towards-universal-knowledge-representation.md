---
layout: note
title: "1.4 Towards a universal knowledge representation"
area: knowledge-graphs
section: "Lecture 1 · Knowledge graphs in the Web of Data"
order: 4
seq: 14
summary: "To understand text, a machine must pin each word to the right entity, place it in classes, and use explicit rules to infer new facts."
reviewed: 2026-12-13
---

<div class="figure" markdown="0">
<svg viewBox="0 0 526 266" role="img" aria-label="Entity disambiguation of Everest" style="width:100%;max-width:640px;font-family:Inter,system-ui,sans-serif">
<defs><marker id="mA" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0 0L10 5L0 10z" fill="#534AB7"/></marker><marker id="mAr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0 0L10 5L0 10z" fill="#A32D2D"/></marker></defs>
<rect x="6" y="104" width="130" height="52" rx="9" fill="#F1EFE8" stroke="#B4B2A9"/><text x="71.0" y="127.0" text-anchor="middle" font-size="17" font-weight="600" fill="#444441">"Everest"</text><text x="71.0" y="145.0" text-anchor="middle" font-size="13" fill="#5F5E5A">text</text>
<path d="M138 130 C 190 130, 190 36, 236 36" fill="none" stroke="#B4B2A9" stroke-width="1" stroke-dasharray="4 4" />
<rect x="240" y="14" width="280" height="44" rx="9" fill="#EEEDFE" stroke="#7F77DD"/><text x="380.0" y="33.0" text-anchor="middle" font-size="15" font-weight="600" fill="#26215C">Everest, Kansas</text><text x="380.0" y="51.0" text-anchor="middle" font-size="13" fill="#3C3489">a small village</text>
<path d="M138 130 C 190 130, 190 86, 236 86" fill="none" stroke="#B4B2A9" stroke-width="1" stroke-dasharray="4 4" />
<rect x="240" y="64" width="280" height="44" rx="9" fill="#EEEDFE" stroke="#7F77DD"/><text x="380.0" y="83.0" text-anchor="middle" font-size="15" font-weight="600" fill="#26215C">Everest gas field</text><text x="380.0" y="101.0" text-anchor="middle" font-size="13" fill="#3C3489">near Scotland</text>
<path d="M138 130 C 190 130, 190 136, 236 136" fill="none" stroke="#B4B2A9" stroke-width="1" stroke-dasharray="4 4" />
<rect x="240" y="114" width="280" height="44" rx="9" fill="#EEEDFE" stroke="#7F77DD"/><text x="380.0" y="133.0" text-anchor="middle" font-size="15" font-weight="600" fill="#26215C">George Everest</text><text x="380.0" y="151.0" text-anchor="middle" font-size="13" fill="#3C3489">Surveyor General of India</text>
<path d="M138 130 C 190 130, 190 186, 236 186" fill="none" stroke="#B4B2A9" stroke-width="1" stroke-dasharray="4 4" />
<rect x="240" y="164" width="280" height="44" rx="9" fill="#EEEDFE" stroke="#7F77DD"/><text x="380.0" y="183.0" text-anchor="middle" font-size="15" font-weight="600" fill="#26215C">Jack Everest</text><text x="380.0" y="201.0" text-anchor="middle" font-size="13" fill="#3C3489">Irish football player</text>
<path d="M138 130 C 190 130, 190 236, 236 236" fill="none" stroke="#534AB7" stroke-width="2"  marker-end="url(#mA)"/>
<rect x="240" y="214" width="280" height="44" rx="9" fill="#534AB7" stroke="#534AB7"/><text x="380.0" y="233.0" text-anchor="middle" font-size="15" font-weight="600" fill="#fff">Mount Everest</text><text x="380.0" y="251.0" text-anchor="middle" font-size="13" fill="#EEEDFE">a mountain</text>
</svg>
</div>

## Key points
- A word like "Everest" can point to many things: a village, a gas field, two people, a mountain
- **Entity disambiguation** picks the right one; **entity resolution** links it to its classes
- Meaning (semantics) of entities and classes must be defined **explicitly**
- **Ontologies** are the knowledge representations that express that meaning
- With logic, a machine can **infer** facts nobody wrote down

## Entities, classes and inference
<div class="figure" markdown="0">
<svg viewBox="-20 0 660 362" role="img" aria-label="Classes, subclasses and logical inference for Mount Everest" style="width:100%;max-width:640px;font-family:Inter,system-ui,sans-serif">
<defs><marker id="mB" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0 0L10 5L0 10z" fill="#534AB7"/></marker><marker id="mBr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0 0L10 5L0 10z" fill="#A32D2D"/></marker></defs>
<rect x="30" y="40" width="170" height="46" rx="9" fill="#E6F1FB" stroke="#378ADD"/><text x="115.0" y="60.0" text-anchor="middle" font-size="15" font-weight="600" fill="#0C447C">Mount Everest</text><text x="115.0" y="78.0" text-anchor="middle" font-size="13" fill="#378ADD">entity</text>
<rect x="400" y="14" width="226" height="262" rx="14" fill="none" stroke="#7F77DD" stroke-dasharray="5 4"/><text x="513" y="34" text-anchor="middle" font-size="12" fill="#888780">classes</text>
<rect x="420" y="44" width="186" height="40" rx="9" fill="#EEEDFE" stroke="#7F77DD"/><text x="513.0" y="69.0" text-anchor="middle" font-size="15" font-weight="600" fill="#26215C">Mountain</text>
<rect x="420" y="96" width="186" height="40" rx="9" fill="#EEEDFE" stroke="#7F77DD"/><text x="513.0" y="121.0" text-anchor="middle" font-size="15" font-weight="600" fill="#26215C">Tourist attraction</text>
<rect x="420" y="148" width="186" height="40" rx="9" fill="#EEEDFE" stroke="#7F77DD"/><text x="513.0" y="173.0" text-anchor="middle" font-size="15" font-weight="600" fill="#26215C">Eight-thousander</text>
<rect x="420" y="200" width="186" height="40" rx="9" fill="#534AB7" stroke="#534AB7"/><text x="513.0" y="225.0" text-anchor="middle" font-size="15" font-weight="600" fill="#fff">Landform</text>
<path d="M202 63 H396" stroke="#534AB7" stroke-width="1.5" marker-end="url(#mB)"/><text x="300" y="55" text-anchor="middle" font-size="13" fill="#3C3489">is a</text>
<rect x="30" y="178" width="170" height="44" rx="9" fill="#EEEDFE" stroke="#7F77DD"/><text x="115.0" y="205.0" text-anchor="middle" font-size="15" font-weight="600" fill="#26215C">Geomorphical unit</text>
<rect x="30" y="274" width="170" height="50" rx="9" fill="#EEEDFE" stroke="#7F77DD"/><text x="115.0" y="296.0" text-anchor="middle" font-size="15" font-weight="600" fill="#26215C">Natural geographic</text><text x="115.0" y="314.0" text-anchor="middle" font-size="13" fill="#3C3489">object</text>
<path d="M418 220 H204" stroke="#534AB7" stroke-width="1.5" marker-end="url(#mB)"/><text x="300" y="212" text-anchor="middle" font-size="13" fill="#3C3489">subclass of</text>
<path d="M115 224 V272" stroke="#534AB7" stroke-width="1.5" marker-end="url(#mB)"/><text x="124" y="252" font-size="13" fill="#3C3489">subclass of</text>
<path d="M115 88 V174" stroke="#A32D2D" stroke-width="1.5" stroke-dasharray="5 4" marker-end="url(#mBr)"/><text x="124" y="136" font-size="13" fill="#A32D2D">is a (inferred)</text>
<path d="M28 63 C -8 63, -8 298, 26 298" fill="none" stroke="#A32D2D" stroke-width="1.5" stroke-dasharray="5 4" marker-end="url(#mBr)"/>
<text x="320" y="350" text-anchor="middle" font-size="13" fill="#A32D2D">red dashed = new facts the machine works out itself</text>
</svg>
</div>

## The same idea in set theory

| Statement | Read as |
| --- | --- |
| MountEverest ∈ Mountain | Mount Everest is a member of the class Mountain |
| Mountain ⊆ Landform | Every mountain is a landform (subclass) |
| Landform ⊆ GeomorphicalUnit | Every landform is a geomorphical unit |
| GeorgeEverest ∈ Person | George Everest is a person |
| Person ∩ Mountain = ∅ | Nothing is both a person and a mountain |
| **Inferred:** MountEverest ∉ Person | So Mount Everest is not a person |
| **Inferred:** GeorgeEverest ∉ Mountain | And George Everest is not a mountain |

## Relationships: properties with domain and range
<div class="figure" markdown="0">
<svg viewBox="0 0 640 266" role="img" aria-label="Properties of Mountain with domain and range" style="width:100%;max-width:640px;font-family:Inter,system-ui,sans-serif">
<defs><marker id="mC" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0 0L10 5L0 10z" fill="#534AB7"/></marker><marker id="mCr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0 0L10 5L0 10z" fill="#A32D2D"/></marker></defs>
<rect x="20" y="20" width="160" height="40" rx="9" fill="#E6F1FB" stroke="#378ADD"/><text x="100.0" y="45.0" text-anchor="middle" font-size="15" font-weight="600" fill="#0C447C">Mount Everest</text>
<path d="M100 62 V104" stroke="#534AB7" stroke-width="1.5" marker-end="url(#mC)"/><text x="108" y="88" font-size="13" fill="#3C3489">is a</text>
<rect x="20" y="108" width="160" height="44" rx="9" fill="#EEEDFE" stroke="#7F77DD"/><text x="100.0" y="127.0" text-anchor="middle" font-size="15" font-weight="600" fill="#26215C">Mountain</text><text x="100.0" y="145.0" text-anchor="middle" font-size="13" fill="#3C3489">class</text>
<path d="M182 130 C 215 130, 215 35, 246 35" fill="none" stroke="#534AB7" stroke-width="1.2" marker-end="url(#mC)"/>
<rect x="250" y="16" width="150" height="38" rx="9" fill="#E6F1FB" stroke="#378ADD"/><text x="325.0" y="40.0" text-anchor="middle" font-size="14" font-weight="600" fill="#0C447C">name</text>
<path d="M402 35 H456" stroke="#534AB7" stroke-width="1.2" marker-end="url(#mC)"/>
<rect x="460" y="16" width="160" height="38" rx="9" fill="#EEEDFE" stroke="#7F77DD"/><text x="540.0" y="40.0" text-anchor="middle" font-size="14" font-weight="600" fill="#26215C">string</text>
<path d="M182 130 C 215 130, 215 95, 246 95" fill="none" stroke="#534AB7" stroke-width="1.2" marker-end="url(#mC)"/>
<rect x="250" y="76" width="150" height="38" rx="9" fill="#E6F1FB" stroke="#378ADD"/><text x="325.0" y="100.0" text-anchor="middle" font-size="14" font-weight="600" fill="#0C447C">elevation</text>
<path d="M402 95 H456" stroke="#534AB7" stroke-width="1.2" marker-end="url(#mC)"/>
<rect x="460" y="76" width="160" height="38" rx="9" fill="#EEEDFE" stroke="#7F77DD"/><text x="540.0" y="100.0" text-anchor="middle" font-size="14" font-weight="600" fill="#26215C">integer</text>
<path d="M182 130 C 215 130, 215 155, 246 155" fill="none" stroke="#534AB7" stroke-width="1.2" marker-end="url(#mC)"/>
<rect x="250" y="136" width="150" height="38" rx="9" fill="#E6F1FB" stroke="#378ADD"/><text x="325.0" y="160.0" text-anchor="middle" font-size="14" font-weight="600" fill="#0C447C">first ascent</text>
<path d="M402 155 H456" stroke="#534AB7" stroke-width="1.2" marker-end="url(#mC)"/>
<rect x="460" y="136" width="160" height="38" rx="9" fill="#EEEDFE" stroke="#7F77DD"/><text x="540.0" y="160.0" text-anchor="middle" font-size="14" font-weight="600" fill="#26215C">date / time</text>
<path d="M182 130 C 215 130, 215 215, 246 215" fill="none" stroke="#534AB7" stroke-width="1.2" marker-end="url(#mC)"/>
<rect x="250" y="196" width="150" height="38" rx="9" fill="#E6F1FB" stroke="#378ADD"/><text x="325.0" y="220.0" text-anchor="middle" font-size="14" font-weight="600" fill="#0C447C">namesake</text>
<path d="M402 215 H456" stroke="#534AB7" stroke-width="1.2" marker-end="url(#mC)"/>
<rect x="460" y="196" width="160" height="38" rx="9" fill="#534AB7" stroke="#534AB7"/><text x="540.0" y="220.0" text-anchor="middle" font-size="14" font-weight="600" fill="#fff">Person</text>
<text x="100" y="256" text-anchor="middle" font-size="12" fill="#888780">class (domain)</text><text x="325" y="256" text-anchor="middle" font-size="12" fill="#888780">property</text><text x="540" y="256" text-anchor="middle" font-size="12" fill="#888780">value type or class (range)</text>
</svg>
</div>

- A **property** connects a class to a value or to another class
- **Domain:** the class the property belongs to (Mountain)
- **Range:** the type of value it takes: text, number, date, or another class (Person)
- "namesake" links two classes: Mount Everest is named after a person, George Everest

## Knowledge representation vs data structures

| | What it adds over a normal data structure |
| --- | --- |
| 1 | **Mathematical logic** gives a formal way to express meaning |
| 2 | Meaning is defined **explicitly**, not left to the reader |
| 3 | Logic enables **inference and reasoning**: new facts from existing ones |

## The Semantic Web
- An **extension** of today's Web, not a replacement
- Meaning is made explicit by formal, standardized knowledge representations (ontologies)
- Machines can then **process meaning** automatically, **integrate** data from different sources, and **deduce** facts that aren't stated
- Think of it as a **global database** of linked statements

*"The Semantic Web is an extension of the current web in which information is given well-defined meaning, better enabling computers and people to work in cooperation."* (Berners-Lee, Hendler and Lassila, 2001)

> **My view:** The difference from a database table is the third point: a table only returns what was stored, while an ontology can reason its way to facts nobody entered.

## From the lecture
- Humans read "the Everest of all problems" from context; machines need it made explicit through **entity disambiguation** and **entity mapping**
- The inference step by step: Mount Everest is a Landform, and every Landform is a Geomorphical unit, so Mount Everest is a Geomorphical unit; one more step makes it a Natural geographic object
- **Namesake:** Mount Everest is named after George Everest, which is why "Person" and "Mountain" must be kept apart by a rule
- A property's range is either a **literal** (plain value: text, number, date) or a **class** (another kind of thing)

## Sources
Knowledge Graphs (openHPI 2020), Lecture 1.4 (slides and video), Prof. Harald Sack and Dr. Mehwish Alam · Berners-Lee, Hendler and Lassila, "The Semantic Web", *Scientific American* 284(5), 2001
