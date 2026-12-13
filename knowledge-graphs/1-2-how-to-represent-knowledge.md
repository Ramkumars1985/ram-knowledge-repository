---
layout: note
title: "1.2 How to represent knowledge"
area: knowledge-graphs
section: "Lecture 1 · Knowledge graphs in the Web of Data"
order: 2
seq: 12
summary: "Natural language is noisy and ambiguous, so machines need a formal representation that captures meaning unambiguously."
reviewed: 2026-12-12
---

<div class="figure" markdown="0">
<svg viewBox="0 0 560 330" role="img" aria-label="Meaning triangle: symbol, concept, object" style="width:100%;max-width:560px;font-family:Inter,system-ui,sans-serif">
<defs><marker id="mt-arr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0 0L10 5L0 10z" fill="#534AB7"/></marker></defs>
<g fill="none" stroke="#534AB7" stroke-width="1.5">
<path d="M150 236 L238 108" marker-end="url(#mt-arr)"/>
<path d="M322 108 L410 236" marker-end="url(#mt-arr)"/>
<path d="M174 268 L384 268" stroke-dasharray="6 5" marker-end="url(#mt-arr)"/>
</g>
<rect x="190" y="40" width="180" height="66" rx="10" fill="#EEEDFE" stroke="#7F77DD"/>
<text x="280" y="68" text-anchor="middle" font-size="16" font-weight="600" fill="#26215C">Concept</text>
<text x="280" y="90" text-anchor="middle" font-size="13" fill="#534AB7">the idea in the mind</text>
<rect x="24" y="236" width="150" height="66" rx="10" fill="#EEEDFE" stroke="#7F77DD"/>
<text x="99" y="264" text-anchor="middle" font-size="16" font-weight="600" fill="#26215C">Symbol</text>
<text x="99" y="286" text-anchor="middle" font-size="13" fill="#534AB7">the word "Jaguar"</text>
<rect x="386" y="236" width="150" height="66" rx="10" fill="#EEEDFE" stroke="#7F77DD"/>
<text x="461" y="264" text-anchor="middle" font-size="16" font-weight="600" fill="#26215C">Object</text>
<text x="461" y="286" text-anchor="middle" font-size="13" fill="#534AB7">car, cat or OS</text>
<text x="168" y="164" text-anchor="end" font-size="13" fill="#3C3489">symbolizes</text>
<text x="392" y="164" font-size="13" fill="#3C3489">refers to</text>
<text x="280" y="254" text-anchor="middle" font-size="13" fill="#3C3489">stands for (only via the concept)</text>
<text x="280" y="22" text-anchor="middle" font-size="12" fill="#888780">context · experience · pragmatics</text>
</svg>
</div>

## Key points
- Knowledge grows step by step: 33.6 is a number, 33.6 m a length, 33.6 m a blue whale's length
- We want to say more: a blue whale *is a* whale, *is a* mammal, *is an* animal
- **Language** is a system of conventional symbols that combine to convey meaning
- A word links to a thing only through a concept in someone's mind, shaped by context
- **Formal knowledge representation** captures meaning unambiguously, as structured data machines can interpret

## The meaning triangle

| Corner | What it is | Jaguar example |
| --- | --- | --- |
| Symbol | The word, sign or sound we use | The word "Jaguar" |
| Concept | The idea the symbol calls up in a mind | The thought of a fast car, or of a big cat |
| Object | The actual thing in the world | A specific car, the animal, or the Mac OS X version |

| Relation | Between | Meaning |
| --- | --- | --- |
| symbolizes | Symbol → Concept | Hearing the word brings an idea to mind |
| refers to | Concept → Object | The idea points to a real thing |
| stands for | Symbol → Object | Only indirect: a word links to a thing through someone's concept |

**Context, experience and pragmatics** decide which concept a symbol calls up. Sender and receiver bring their own experience, so "Jaguar" can mean a car to one and a cat to the other.

## Why natural language is hard for machines
<div class="figure" markdown="0">
<svg viewBox="0 0 640 222" role="img" aria-label="Encoding channel decoding model" style="width:100%;max-width:640px;font-family:Inter,system-ui,sans-serif">
<defs><marker id="ar-Encodi" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0 0L10 5L0 10z" fill="#534AB7"/></marker></defs>
<rect x="10" y="10" width="190" height="200" rx="12" fill="#EEEDFE" stroke="#7F77DD"/>
<text x="105" y="36" text-anchor="middle" font-size="15" font-weight="600" fill="#26215C">Sender</text>
<rect x="440" y="10" width="190" height="200" rx="12" fill="#EEEDFE" stroke="#7F77DD"/>
<text x="535" y="36" text-anchor="middle" font-size="15" font-weight="600" fill="#26215C">Receiver</text>
<rect x="45" y="56" width="120" height="34" rx="8" fill="#fff" stroke="#7F77DD"/><text x="105" y="78" text-anchor="middle" font-size="13" fill="#26215C">Message</text>
<rect x="45" y="160" width="120" height="34" rx="8" fill="#fff" stroke="#7F77DD"/><text x="105" y="182" text-anchor="middle" font-size="13" fill="#26215C">Information</text>
<rect x="475" y="56" width="120" height="34" rx="8" fill="#fff" stroke="#7F77DD"/><text x="535" y="78" text-anchor="middle" font-size="13" fill="#26215C">Message</text>
<rect x="475" y="160" width="120" height="34" rx="8" fill="#fff" stroke="#7F77DD"/><text x="535" y="182" text-anchor="middle" font-size="13" fill="#26215C">Information</text>
<path d="M105 158 V94" stroke="#534AB7" stroke-width="1.5" marker-end="url(#ar-Encodi)"/><text x="112" y="130" font-size="12" fill="#3C3489">encoding</text>
<path d="M535 92 V156" stroke="#534AB7" stroke-width="1.5" marker-end="url(#ar-Encodi)"/><text x="542" y="130" font-size="12" fill="#3C3489">decoding</text>
<rect x="215" y="52" width="210" height="42" rx="8" fill="#FCEBEB" stroke="#A32D2D" stroke-dasharray="5 4"/>
<text x="320" y="70" text-anchor="middle" font-size="13" font-weight="600" fill="#A32D2D">Channel</text>
<text x="320" y="86" text-anchor="middle" font-size="12" fill="#A32D2D">1 · noise, information loss</text>
<path d="M167 73 H211" stroke="#534AB7" stroke-width="1.5" marker-end="url(#ar-Encodi)"/>
<path d="M427 73 H471" stroke="#534AB7" stroke-width="1.5" marker-end="url(#ar-Encodi)"/>
<rect x="215" y="140" width="210" height="58" rx="8" fill="#FCEBEB" stroke="#A32D2D" stroke-dasharray="5 4"/>
<text x="320" y="164" text-anchor="middle" font-size="12" fill="#A32D2D">2 · encoding and decoding</text>
<text x="320" y="182" text-anchor="middle" font-size="12" fill="#A32D2D">don't match</text>
</svg>
</div>

| Problem | What happens | Example |
| --- | --- | --- |
| Noise and information loss | The message is damaged on its way through the channel | Parts of a message get lost |
| Insufficient encoding and decoding | Sender and receiver translate meaning differently | You meant one thing, they understood another |
| Paraphrasing | Many words for one meaning | "Largest blue whale is 33.6 m" = "No blue whale is longer than 33.6 m" |
| Ambiguity | One word, many meanings | "Jaguar": the car, the cat, or the Mac OS X version |

## What we want to express about whales
- **Classes:** a blue whale is a whale; a whale is a mammal; a mammal is an animal
- **Relationships:** whales live in oceans; an ocean is a body of water
- **Individuals:** Moby is a specific blue whale that lives in the Atlantic
- **Rules:** no blue whale is longer than 33.6 m, so Moby isn't either
- **Revising:** a longer whale is either not a blue whale, or our rule must change

> **My view:** Formal representation is what lets a machine read "Jaguar" the same way every time, which plain text can't guarantee.

## From the lecture
- Communication example: speaking in a noisy room full of people, where the listener misses words (noise and information loss)
- The meaning triangle goes back to Aristotle, though Ogden and Richards drew it in the 1920s
- Linguist Ferdinand de Saussure's line "I'm a linguist, I love language more than most people" shows ambiguity in a whole sentence, not just a word
- **Formal knowledge representation** is a field of AI: it captures concepts, properties, relations and entities of a domain as structured data
- Machines must **understand**, not just parse: like an HTML parser, reading correctly isn't enough; they must interpret and act correctly

## Sources
Knowledge Graphs (openHPI 2020), Lecture 1.2 (slides and video), Prof. Harald Sack and Dr. Mehwish Alam · Semiotic triangle: Ogden and Richards, *The Meaning of Meaning* (1923) · Communication model: Meinel and Sack, *Digital Communication* (Springer, 2014)
