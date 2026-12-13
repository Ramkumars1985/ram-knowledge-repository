---
layout: note
title: "1.3 The art of understanding"
area: knowledge-graphs
section: "Lecture 1 · Knowledge graphs in the Web of Data"
order: 3
seq: 13
summary: "Understanding means interpreting a message correctly, which depends on syntax, semantics, context, pragmatics and experience."
reviewed: 2026-12-12
---

<div class="figure" markdown="0">
<svg viewBox="0 0 600 312" role="img" aria-label="Five factors of correct interpretation" style="width:100%;max-width:600px;font-family:Inter,system-ui,sans-serif">
<defs><marker id="ar-five" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0 0L10 5L0 10z" fill="#534AB7"/></marker></defs>
<path d="M100 82 L190 124" stroke="#534AB7" stroke-width="1.5" marker-end="url(#ar-five)"/>
<path d="M300 82 L300 124" stroke="#534AB7" stroke-width="1.5" marker-end="url(#ar-five)"/>
<path d="M500 82 L410 124" stroke="#534AB7" stroke-width="1.5" marker-end="url(#ar-five)"/>
<path d="M190 230 L190 204" stroke="#534AB7" stroke-width="1.5" marker-end="url(#ar-five)"/>
<path d="M410 230 L410 204" stroke="#534AB7" stroke-width="1.5" marker-end="url(#ar-five)"/>
<rect x="20" y="20" width="160" height="62" rx="10" fill="#EEEDFE" stroke="#7F77DD"/>
<text x="100" y="48" text-anchor="middle" font-size="17" font-weight="600" fill="#26215C">Syntax</text>
<text x="100" y="69" text-anchor="middle" font-size="14" fill="#3C3489">structure</text>
<rect x="220" y="20" width="160" height="62" rx="10" fill="#EEEDFE" stroke="#7F77DD"/>
<text x="300" y="48" text-anchor="middle" font-size="17" font-weight="600" fill="#26215C">Semantics</text>
<text x="300" y="69" text-anchor="middle" font-size="14" fill="#3C3489">meaning</text>
<rect x="420" y="20" width="160" height="62" rx="10" fill="#EEEDFE" stroke="#7F77DD"/>
<text x="500" y="48" text-anchor="middle" font-size="17" font-weight="600" fill="#26215C">Context</text>
<text x="500" y="69" text-anchor="middle" font-size="14" fill="#3C3489">surroundings</text>
<rect x="110" y="230" width="160" height="62" rx="10" fill="#EEEDFE" stroke="#7F77DD"/>
<text x="190" y="258" text-anchor="middle" font-size="17" font-weight="600" fill="#26215C">Pragmatics</text>
<text x="190" y="279" text-anchor="middle" font-size="14" fill="#3C3489">intention</text>
<rect x="330" y="230" width="160" height="62" rx="10" fill="#EEEDFE" stroke="#7F77DD"/>
<text x="410" y="258" text-anchor="middle" font-size="17" font-weight="600" fill="#26215C">Experience</text>
<text x="410" y="279" text-anchor="middle" font-size="14" fill="#3C3489">world knowledge</text>
<rect x="170" y="128" width="260" height="72" rx="12" fill="#534AB7"/>
<text x="300" y="159" text-anchor="middle" font-size="17" font-weight="600" fill="#fff">Correct interpretation</text>
<text x="300" y="182" text-anchor="middle" font-size="15" fill="#EEEDFE">= understanding</text>
</svg>
</div>

## Key points
- **Understanding** is the ability to grasp the meaning of information
- A sender conveys information in a message, using a language, to a receiver
- The receiver understands only if they **interpret** it correctly
- Correct interpretation depends on five things: syntax, semantics, context, pragmatics and experience
- Machines lack experience, so meaning must be made explicit for them

## The five factors

| Factor | Origin | What it means | "Jaguar" example |
| --- | --- | --- | --- |
| Syntax | Greek: arrangement | Rules for building well-formed expressions; in computing, the structure of data | "Jaguar" is a valid word, letters in the right order |
| Semantics | Greek: character | The study of meaning; complex meaning built from simple concepts by syntax rules | "Jaguar" can mean a car, a cat or an OS |
| Context | Latin: interwoven | Everything surrounding a symbol that shapes how it's read | "She drove the Jaguar" points to the car |
| Pragmatics | Greek: action | The speaker's intention; how context adds to meaning | A car dealer saying "Jaguar" means the car |
| Experience | | What you've learned about the world; common sense or world knowledge | Knowing car brands makes you think of the car |

## Successful communication
<div class="figure" markdown="0">
<svg viewBox="0 0 640 262" role="img" aria-label="Sender, message and receiver" style="width:100%;max-width:640px;font-family:Inter,system-ui,sans-serif">
<defs><marker id="ar-Sender" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0 0L10 5L0 10z" fill="#534AB7"/></marker></defs>
<rect x="10" y="26" width="620" height="226" rx="14" fill="none" stroke="#7F77DD" stroke-dasharray="6 5"/>
<text x="26" y="48" font-size="13" font-weight="600" fill="#3C3489">Context surrounds sender, message and receiver</text>
<rect x="34" y="72" width="180" height="128" rx="10" fill="#EEEDFE" stroke="#7F77DD"/>
<text x="124" y="100" text-anchor="middle" font-size="16" font-weight="600" fill="#26215C">Sender</text>
<text x="124" y="130" text-anchor="middle" font-size="13" fill="#3C3489">Pragmatics:</text>
<text x="124" y="148" text-anchor="middle" font-size="13" fill="#3C3489">what I intend</text>
<text x="124" y="180" text-anchor="middle" font-size="13" fill="#3C3489">+ my experience</text>
<rect x="426" y="72" width="180" height="128" rx="10" fill="#EEEDFE" stroke="#7F77DD"/>
<text x="516" y="100" text-anchor="middle" font-size="16" font-weight="600" fill="#26215C">Receiver</text>
<text x="516" y="130" text-anchor="middle" font-size="13" fill="#3C3489">Semantics:</text>
<text x="516" y="148" text-anchor="middle" font-size="13" fill="#3C3489">what I interpret</text>
<text x="516" y="180" text-anchor="middle" font-size="13" fill="#3C3489">+ my experience</text>
<rect x="262" y="116" width="116" height="40" rx="20" fill="#fff" stroke="#534AB7" stroke-width="1.5"/>
<text x="320" y="141" text-anchor="middle" font-size="15" font-weight="600" fill="#26215C">"Jaguar"</text>
<path d="M216 136 H258" stroke="#534AB7" stroke-width="1.5" marker-end="url(#ar-Sender)"/>
<path d="M380 136 H422" stroke="#534AB7" stroke-width="1.5" marker-end="url(#ar-Sender)"/>
<text x="320" y="100" text-anchor="middle" font-size="13" fill="#3C3489">Syntax: sent correctly</text>
<text x="320" y="232" text-anchor="middle" font-size="14" font-weight="600" fill="#0F6E56">Same meaning on both sides = understanding</text>
</svg>
</div>

- **Syntax:** the information must be transmitted correctly
- **Semantics:** its meaning must be interpreted correctly, which is understanding
- Understanding depends on the **context** of sender and receiver, and the sender's **pragmatics**
- Personal **experience** decides how each side reads the semantics, context and pragmatics

> **My view:** People fill gaps with experience; machines can't. A knowledge graph is how we hand machines the context and world knowledge they lack.

## From the lecture
- **"Climate change is the Everest of all problems":** "Everest" is ambiguous, but context makes it mean the highest, hardest problem
- **Syntax:** a parser can confirm HTML is well-formed without understanding its content
- **Context** includes the social setting: tone of voice, loudness, and who is listening
- **Pragmatics:** the same words can be meant seriously, ironically or as a joke
- **Experience:** someone who has only met kind people reads a message differently from someone used to a competitive world

## Sources
Knowledge Graphs (openHPI 2020), Lecture 1.3 (slides and video), Prof. Harald Sack and Dr. Mehwish Alam · Meaning triangle: Ogden and Richards, *The Meaning of Meaning* (1923)
