---
layout: note
title: "2.0 Overview: basic semantic technologies"
area: knowledge-graphs
section: "Lecture 2 · Basic semantic technologies"
order: 0
seq: 20
summary: "Lecture 2 builds the basics step by step: name things with URIs, state facts in RDF, write them in Turtle, model with RDFS, and infer new facts."
reviewed: 2026-12-16
---

<div class="figure" markdown="0">
<svg viewBox="0 0 640 266" role="img" aria-label="Roadmap of lecture 2: six parts and one excursion" style="width:100%;max-width:640px;font-family:Inter,system-ui,sans-serif">
<defs><marker id="mR" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0 0L10 5L0 10z" fill="#534AB7"/></marker><marker id="mRg" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0 0L10 5L0 10z" fill="#B4B2A9"/></marker></defs>
<rect x="12" y="16" width="192" height="70" rx="9" fill="#EEEDFE" stroke="#7F77DD"/><text x="108" y="38" text-anchor="middle" font-size="12" font-weight="600" fill="#7F77DD">2.1</text><text x="108" y="60" text-anchor="middle" font-size="15" font-weight="600" fill="#26215C">Identify and access</text><text x="108" y="77" text-anchor="middle" font-size="13" fill="#3C3489">URIs and HTTP</text>
<rect x="228" y="16" width="192" height="70" rx="9" fill="#EEEDFE" stroke="#7F77DD"/><text x="324" y="38" text-anchor="middle" font-size="12" font-weight="600" fill="#7F77DD">2.2</text><text x="324" y="60" text-anchor="middle" font-size="15" font-weight="600" fill="#26215C">Simple facts</text><text x="324" y="77" text-anchor="middle" font-size="13" fill="#3C3489">RDF triples</text>
<rect x="444" y="16" width="192" height="70" rx="9" fill="#EEEDFE" stroke="#7F77DD"/><text x="540" y="38" text-anchor="middle" font-size="12" font-weight="600" fill="#7F77DD">2.3</text><text x="540" y="60" text-anchor="middle" font-size="15" font-weight="600" fill="#26215C">Write them down</text><text x="540" y="77" text-anchor="middle" font-size="13" fill="#3C3489">Turtle syntax</text>
<path d="M206 51 H224" stroke="#534AB7" stroke-width="1.5" marker-end="url(#mR)"/><path d="M422 51 H440" stroke="#534AB7" stroke-width="1.5" marker-end="url(#mR)"/>
<path d="M540 88 V105 H108 V120" fill="none" stroke="#534AB7" stroke-width="1.5" marker-end="url(#mR)"/>
<rect x="12" y="124" width="192" height="70" rx="9" fill="#EEEDFE" stroke="#7F77DD"/><text x="108" y="146" text-anchor="middle" font-size="12" font-weight="600" fill="#7F77DD">2.4</text><text x="108" y="168" text-anchor="middle" font-size="15" font-weight="600" fill="#26215C">Complex structures</text><text x="108" y="185" text-anchor="middle" font-size="13" fill="#3C3489">lists and reification</text>
<rect x="228" y="124" width="192" height="70" rx="9" fill="#EEEDFE" stroke="#7F77DD"/><text x="324" y="146" text-anchor="middle" font-size="12" font-weight="600" fill="#7F77DD">2.5</text><text x="324" y="168" text-anchor="middle" font-size="15" font-weight="600" fill="#26215C">Build a model</text><text x="324" y="185" text-anchor="middle" font-size="13" fill="#3C3489">RDF Schema (RDFS)</text>
<rect x="444" y="124" width="192" height="70" rx="9" fill="#534AB7" stroke="#534AB7"/><text x="540" y="146" text-anchor="middle" font-size="12" font-weight="600" fill="#EEEDFE">2.6</text><text x="540" y="168" text-anchor="middle" font-size="15" font-weight="600" fill="#fff">Draw conclusions</text><text x="540" y="185" text-anchor="middle" font-size="13" fill="#EEEDFE">inference with RDF(S)</text>
<path d="M206 159 H224" stroke="#534AB7" stroke-width="1.5" marker-end="url(#mR)"/><path d="M422 159 H440" stroke="#534AB7" stroke-width="1.5" marker-end="url(#mR)"/>
<path d="M540 196 V210" stroke="#B4B2A9" stroke-width="1.2" stroke-dasharray="4 3" marker-end="url(#mRg)"/>
<rect x="12" y="214" width="624" height="42" rx="9" fill="none" stroke="#B4B2A9" stroke-dasharray="5 4"/><text x="324" y="240" text-anchor="middle" font-size="14" fill="#5F5E5A"><tspan font-weight="600">Excursion · RDFa</tspan>: putting RDF inside HTML web pages</text>
</svg>
</div>

## Key points
- Lecture 2 covers the basics: naming things, stating facts, modelling, inferring
- **URIs** and **HTTP** identify things and fetch information about them
- **RDF** states simple facts; **Turtle** is the easiest way to write them
- **Lists** and **reification** handle facts too complex for one triple
- **RDFS** adds a model on top of RDF, and with it logical inference

## From the lecture
- RDF can be written down in many ways, called **serializations**; the course uses Turtle because it is one of the easiest to read
- RDF alone often can't capture the whole meaning of something, which is why RDFS follows
- **Excursions** are extras, not part of the core curriculum: they add background and show applications
- The opening picture, a *Dr Jekyll and Mr Hyde* poster: things are not always what they seem, which leads into 2.1 on identifying things

## Sources
Knowledge Graphs (openHPI 2020), Lecture 2.0 Overview (slides and video), Prof. Harald Sack and Dr. Mehwish Alam
