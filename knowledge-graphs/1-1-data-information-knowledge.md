---
layout: note
title: "1.1 Data, information and knowledge"
area: knowledge-graphs
section: "Lecture 1 · Knowledge graphs in the Web of Data"
order: 1
seq: 11
summary: "Data gains meaning and becomes information; information made useful becomes knowledge."
reviewed: 2026-12-12
---

```mermaid
flowchart BT
  D["Data<br/>raw symbols: 33.6"] -->|"by convention"| I["Information<br/>data with meaning: 33.6 m"]
  I -->|"by cognition"| K["Knowledge<br/>a blue whale is an animal, max length 33.6 m"]
  K -->|"by contemplation"| W["Wisdom<br/>sound judgment"]
```

## Key points
- **Data** is raw: "33.6" means nothing on its own
- **Information** is data with meaning: "33.6 m" answers who, what, when, where, how many
- **Knowledge** is information collected to be useful: a whale *is an* animal, max length 33.6 m
- Philosophers define knowledge as a *justified true belief*
- To share knowledge, people and machines need a common language

## How each level is reached

| Step | Means | Whale example |
| --- | --- | --- |
| Convention (data → information) | Applying an agreed rule for what a symbol means | "33.6" becomes "33.6 m": "m" means metres |
| Cognition (information → knowledge) | Connecting facts and understanding how they fit | A blue whale is an animal that grows up to 33.6 m |
| Contemplation (knowledge → wisdom) | Reflecting and judging what it means | It's the largest animal on Earth, so worth protecting |

## Compare
<div class="figure" markdown="0">
<svg viewBox="0 0 640 240" role="img" aria-label="Language layers staircase" style="width:100%;max-width:640px;font-family:Inter,system-ui,sans-serif">
<defs><marker id="ar-Langua" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0 0L10 5L0 10z" fill="#534AB7"/></marker></defs>
<rect x="20" y="186" width="112" height="44" rx="8" fill="#EEEDFE" stroke="#7F77DD"/>
<text x="76" y="208" text-anchor="middle" font-size="14" font-weight="600" fill="#26215C">Syntax</text>
<text x="76" y="225" text-anchor="middle" font-size="12" fill="#3C3489">symbols</text>
<rect x="142" y="152" width="112" height="78" rx="8" fill="#EEEDFE" stroke="#7F77DD"/>
<text x="198" y="174" text-anchor="middle" font-size="14" font-weight="600" fill="#26215C">Semantics</text>
<text x="198" y="191" text-anchor="middle" font-size="12" fill="#3C3489">meaning</text>
<rect x="264" y="118" width="112" height="112" rx="8" fill="#EEEDFE" stroke="#7F77DD"/>
<text x="320" y="140" text-anchor="middle" font-size="14" font-weight="600" fill="#26215C">Taxonomy</text>
<text x="320" y="157" text-anchor="middle" font-size="12" fill="#3C3489">categories</text>
<rect x="386" y="84" width="112" height="146" rx="8" fill="#EEEDFE" stroke="#7F77DD"/>
<text x="442" y="106" text-anchor="middle" font-size="14" font-weight="600" fill="#26215C">Thesaurus</text>
<text x="442" y="123" text-anchor="middle" font-size="12" fill="#3C3489">associations</text>
<rect x="508" y="50" width="112" height="180" rx="8" fill="#534AB7" stroke="#7F77DD"/>
<text x="564" y="72" text-anchor="middle" font-size="14" font-weight="600" fill="#fff">Ontology</text>
<text x="564" y="89" text-anchor="middle" font-size="12" fill="#EEEDFE">rules</text>
<path d="M30 20 H590" stroke="#888780" stroke-width="1" marker-end="url(#ar-Langua)"/>
<text x="30" y="14" font-size="12" fill="#888780">more shared meaning, more formal</text>
</svg>
</div>

| Layer of a common language | What it adds |
| --- | --- |
| Syntax | Shared symbols and concepts |
| Semantics | Agreement on what they mean |
| Taxonomy | Concepts classified into categories |
| Thesaurus | Associations between concepts |
| Ontology | Rules on which relationships are allowed |

> **My view:** Most data platforms stop at information. Ontologies are what move an estate from information to knowledge that agents can use.

## From the lecture
- **Data** simply exists, with no significance beyond itself; **information** is data given meaning by connecting it to other data, useful or not
- **Wisdom** comes from grasping the principles behind how knowledge connects; the whole climb from data to wisdom is **understanding**
- Knowledge graphs work at the knowledge level: **knowledge is information enriched with semantics**, and the meaning is made explicit
- **Justified true belief:** of everything I believe, some is true; knowledge is the part I'm also justified in believing (S knows P only if P is true, S believes P, and S is justified)
- The whale has a Latin name, *Balaenoptera musculus*: a formal name is one step towards explicit meaning

## Sources
Knowledge Graphs (openHPI 2020), Lecture 1.1 (slides and video), Prof. Harald Sack and Dr. Mehwish Alam · DIKW pyramid (Ackoff, 1989) · [The Analysis of Knowledge](https://plato.stanford.edu/entries/knowledge-analysis/), Stanford Encyclopedia of Philosophy
