---
layout: note
title: "4.0 Overview: knowledge representation with ontologies"
area: knowledge-graphs
section: "Lecture 4 · Knowledge representation with ontologies"
order: 0
seq: 40
summary: "Lecture 4 moves from RDF(S) to ontologies: why they need logic, a recap of the logics behind them, then OWL and how to design your own ontology."
reviewed: 2026-12-19
---

<div class="figure" markdown="0">
<svg viewBox="0 0 640 312" role="img" aria-label="Roadmap of lecture 4: 4.1 history of ontologies, 4.2 why we need logic, excursions 4 and 5 on essential logics and description logics, 4.3 to 4.5 on OWL, and 4.6 designing your own ontology" style="width:100%;max-width:640px;font-family:Inter,system-ui,sans-serif">
<defs><marker id="m40" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0 0L10 5L0 10z" fill="#534AB7"/></marker></defs>
<rect x="12" y="16" width="192" height="70" rx="9" fill="#EEEDFE" stroke="#7F77DD"/><text x="108" y="38" text-anchor="middle" font-size="12" font-weight="600" fill="#7F77DD">4.1</text><text x="108" y="60" text-anchor="middle" font-size="15" font-weight="600" fill="#26215C">History of ontologies</text><text x="108" y="77" text-anchor="middle" font-size="13" fill="#3C3489">from philosophy to CS</text>
<rect x="228" y="16" width="192" height="70" rx="9" fill="#EEEDFE" stroke="#7F77DD"/><text x="324" y="38" text-anchor="middle" font-size="12" font-weight="600" fill="#7F77DD">4.2</text><text x="324" y="60" text-anchor="middle" font-size="15" font-weight="600" fill="#26215C">Why we need logic</text><text x="324" y="77" text-anchor="middle" font-size="13" fill="#3C3489">where RDF(S) falls short</text>
<rect x="444" y="16" width="192" height="70" rx="9" fill="none" stroke="#B4B2A9" stroke-dasharray="5 4"/><text x="540" y="38" text-anchor="middle" font-size="12" font-weight="600" fill="#888780">Excursion 4</text><text x="540" y="60" text-anchor="middle" font-size="15" font-weight="600" fill="#444441">Essential logics</text><text x="540" y="77" text-anchor="middle" font-size="13" fill="#5F5E5A">propositional, first-order</text>
<path d="M206 51 H224" stroke="#534AB7" stroke-width="1.5" marker-end="url(#m40)"/><path d="M422 51 H440" stroke="#534AB7" stroke-width="1.5" marker-end="url(#m40)"/>
<path d="M540 88 V105 H108 V120" fill="none" stroke="#534AB7" stroke-width="1.5" marker-end="url(#m40)"/>
<rect x="12" y="124" width="192" height="70" rx="9" fill="none" stroke="#B4B2A9" stroke-dasharray="5 4"/><text x="108" y="146" text-anchor="middle" font-size="12" font-weight="600" fill="#888780">Excursion 5</text><text x="108" y="168" text-anchor="middle" font-size="15" font-weight="600" fill="#444441">Description logics</text><text x="108" y="185" text-anchor="middle" font-size="13" fill="#5F5E5A">the logic behind OWL</text>
<rect x="228" y="124" width="192" height="70" rx="9" fill="#EEEDFE" stroke="#7F77DD"/><text x="324" y="146" text-anchor="middle" font-size="12" font-weight="600" fill="#7F77DD">4.3</text><text x="324" y="168" text-anchor="middle" font-size="15" font-weight="600" fill="#26215C">First steps in OWL</text><text x="324" y="185" text-anchor="middle" font-size="13" fill="#3C3489">Web Ontology Language</text>
<rect x="444" y="124" width="192" height="70" rx="9" fill="#EEEDFE" stroke="#7F77DD"/><text x="540" y="146" text-anchor="middle" font-size="12" font-weight="600" fill="#7F77DD">4.4</text><text x="540" y="168" text-anchor="middle" font-size="15" font-weight="600" fill="#26215C">More OWL</text><text x="540" y="185" text-anchor="middle" font-size="13" fill="#3C3489">going deeper</text>
<path d="M206 159 H224" stroke="#534AB7" stroke-width="1.5" marker-end="url(#m40)"/><path d="M422 159 H440" stroke="#534AB7" stroke-width="1.5" marker-end="url(#m40)"/>
<path d="M540 196 V213 H108 V228" fill="none" stroke="#534AB7" stroke-width="1.5" marker-end="url(#m40)"/>
<rect x="12" y="232" width="192" height="70" rx="9" fill="#EEEDFE" stroke="#7F77DD"/><text x="108" y="254" text-anchor="middle" font-size="12" font-weight="600" fill="#7F77DD">4.5</text><text x="108" y="276" text-anchor="middle" font-size="15" font-weight="600" fill="#26215C">OWL and beyond</text><text x="108" y="293" text-anchor="middle" font-size="13" fill="#3C3489">and what lies beyond</text>
<rect x="228" y="232" width="192" height="70" rx="9" fill="#534AB7" stroke="#534AB7"/><text x="324" y="254" text-anchor="middle" font-size="12" font-weight="600" fill="#EEEDFE">4.6</text><text x="324" y="276" text-anchor="middle" font-size="15" font-weight="600" fill="#fff">Design your own</text><text x="324" y="293" text-anchor="middle" font-size="13" fill="#EEEDFE">ontology methodology</text>
<path d="M206 267 H224" stroke="#534AB7" stroke-width="1.5" marker-end="url(#m40)"/>
<rect x="444" y="232" width="192" height="70" rx="9" fill="#F1EFE8"/><text x="540" y="262" text-anchor="middle" font-size="13" fill="#5F5E5A">Logic first,</text><text x="540" y="281" text-anchor="middle" font-size="13" font-weight="600" fill="#444441">then OWL built on it</text>
</svg>
</div>

## Key points
- **Ontologies** are full knowledge representations, and they are built on **logic**
- 4.1 traces the word from philosophy (Plato, Aristotle) to computer science
- 4.2 shows why RDF(S) is not enough, and so why logic is needed
- Two excursions recap **propositional** and **first-order logic**, then **description logics**
- **OWL**, the Web Ontology Language, puts description logics to work (4.3–4.5)

## From the lecture
- The excursions are there because many students don't know mathematical logic yet: propositional and first-order logic "you probably already know from school"
- Those two logics are not well suited to knowledge representation, which is why description logics come next
- OWL is how description logics are written down on the web; 4.3 and 4.4 go deeper step by step
- The lecture ends practically: methods for designing your own ontology (4.6)

## Sources
Knowledge Graphs (openHPI 2020), Lecture 4.0 Overview (slides and audio), Prof. Harald Sack and Dr. Mehwish Alam
