---
layout: note
title: "1.6 Linked Data and the Web of Data"
area: knowledge-graphs
section: "Lecture 1 · Knowledge graphs in the Web of Data"
order: 6
seq: 16
summary: "Linked Data publishes data on the Web with URIs, HTTP and RDF, and links datasets to each other, turning closed data islands into one Web of Data."
reviewed: 2026-12-13
---

<div class="figure" markdown="0">
<svg viewBox="0 0 640 292" role="img" aria-label="Traditional Web data islands, each behind its own API, compared with a shared Linked Data layer" style="width:100%;max-width:640px;font-family:Inter,system-ui,sans-serif">
<path d="M320 8 V288" stroke="#B4B2A9" stroke-width="1" stroke-dasharray="4 4"/>
<text x="160" y="20" text-anchor="middle" font-size="14" font-weight="600" fill="#444441">Traditional Web: data islands</text>
<text x="480" y="20" text-anchor="middle" font-size="14" font-weight="600" fill="#444441">Web of Data: a Linked Data layer</text>
<rect x="85" y="34" width="150" height="36" rx="9" fill="#E6F1FB" stroke="#378ADD"/><text x="160" y="57" text-anchor="middle" font-size="15" font-weight="600" fill="#0C447C">Mashup app</text>
<path d="M60 116 L130 70 M160 116 V70 M260 116 L190 70" stroke="#B4B2A9" stroke-width="1.2" fill="none"/>
<rect x="20" y="116" width="80" height="32" rx="8" fill="#FCEBEB" stroke="#A32D2D"/><text x="60" y="137" text-anchor="middle" font-size="13" font-weight="600" fill="#A32D2D">API 1</text>
<rect x="120" y="116" width="80" height="32" rx="8" fill="#FCEBEB" stroke="#A32D2D"/><text x="160" y="137" text-anchor="middle" font-size="13" font-weight="600" fill="#A32D2D">API 2</text>
<rect x="220" y="116" width="80" height="32" rx="8" fill="#FCEBEB" stroke="#A32D2D"/><text x="260" y="137" text-anchor="middle" font-size="13" font-weight="600" fill="#A32D2D">API 3</text>
<path d="M60 200 V148 M160 200 V148 M260 200 V148" stroke="#B4B2A9" stroke-width="1.2"/>
<rect x="20" y="200" width="80" height="36" rx="8" fill="#F1EFE8" stroke="#B4B2A9"/><text x="60" y="223" text-anchor="middle" font-size="14" font-weight="600" fill="#444441">DB 1</text>
<rect x="120" y="200" width="80" height="36" rx="8" fill="#F1EFE8" stroke="#B4B2A9"/><text x="160" y="223" text-anchor="middle" font-size="14" font-weight="600" fill="#444441">DB 2</text>
<rect x="220" y="200" width="80" height="36" rx="8" fill="#F1EFE8" stroke="#B4B2A9"/><text x="260" y="223" text-anchor="middle" font-size="14" font-weight="600" fill="#444441">DB 3</text>
<text x="160" y="262" text-anchor="middle" font-size="13" fill="#A32D2D">each source needs its own API,</text><text x="160" y="280" text-anchor="middle" font-size="13" fill="#A32D2D">and the APIs keep changing</text>
<rect x="405" y="34" width="150" height="36" rx="9" fill="#E6F1FB" stroke="#378ADD"/><text x="480" y="57" text-anchor="middle" font-size="15" font-weight="600" fill="#0C447C">Any application</text>
<path d="M480 70 V96" stroke="#534AB7" stroke-width="1.5"/><text x="490" y="88" font-size="12" fill="#3C3489">HTTP + RDF for all</text>
<rect x="340" y="96" width="280" height="80" rx="12" fill="#EEEDFE" stroke="#7F77DD"/><text x="350" y="113" font-size="12" font-weight="600" fill="#3C3489">Linked Data layer</text>
<path d="M415 136 H445 M515 136 H545" stroke="#534AB7" stroke-width="2.5"/>
<rect x="345" y="122" width="70" height="28" rx="8" fill="#534AB7" stroke="#534AB7"/><text x="380" y="141" text-anchor="middle" font-size="13" font-weight="600" fill="#fff">RDF</text>
<rect x="445" y="122" width="70" height="28" rx="8" fill="#534AB7" stroke="#534AB7"/><text x="480" y="141" text-anchor="middle" font-size="13" font-weight="600" fill="#fff">RDF</text>
<rect x="545" y="122" width="70" height="28" rx="8" fill="#534AB7" stroke="#534AB7"/><text x="580" y="141" text-anchor="middle" font-size="13" font-weight="600" fill="#fff">RDF</text>
<text x="480" y="168" text-anchor="middle" font-size="12" fill="#3C3489">linked to each other via URIs</text>
<path d="M380 200 V176 M480 200 V176 M580 200 V176" stroke="#B4B2A9" stroke-width="1.2"/>
<rect x="345" y="200" width="70" height="36" rx="8" fill="#F1EFE8" stroke="#B4B2A9"/><text x="380" y="223" text-anchor="middle" font-size="14" font-weight="600" fill="#444441">DB 1</text>
<rect x="445" y="200" width="70" height="36" rx="8" fill="#F1EFE8" stroke="#B4B2A9"/><text x="480" y="223" text-anchor="middle" font-size="14" font-weight="600" fill="#444441">DB 2</text>
<rect x="545" y="200" width="70" height="36" rx="8" fill="#F1EFE8" stroke="#B4B2A9"/><text x="580" y="223" text-anchor="middle" font-size="14" font-weight="600" fill="#444441">DB 3</text>
<text x="480" y="262" text-anchor="middle" font-size="13" fill="#0F6E56">one standard way in,</text><text x="480" y="280" text-anchor="middle" font-size="13" fill="#0F6E56">and the sources link to each other</text>
</svg>
</div>

## Key points
- The Web of Data keeps HTTP, swapping URLs for URIs and HTML for RDF
- It works like one huge, decentralized database of machine-understandable data
- Traditional Web APIs lock data in islands; each differs and keeps changing
- A **Linked Data layer** gives every source the same generic interface
- Four **principles** and five **stars** describe how to publish data well

## From documents to data

| | Web of documents | Web of data |
| --- | --- | --- |
| Identify | **URL**: the address of a page | **URI**: a name for anything, such as a person or a mountain |
| Transport | **HTTP** | **HTTP**, unchanged |
| Represent | **HTML**, for people to read | **RDF**, for machines to understand |
| Links connect | pages | things |

*"The web of human-readable document is being merged with a web of machine understandable data. The potential of the mixture of humans and machines working together and communication through the web could be immense."* (Tim Berners-Lee, 1998)

## Linked Data principles
1. Use **URIs** as names for things
2. Use **HTTP** URIs, so that people can look up those names
3. When someone looks up a URI, return useful information using the standards (**RDF**, **SPARQL**)
4. Include **links** to other URIs, so that they can discover more things

(Tim Berners-Lee, 2006)

## The Web of Data today
- The **Linked Open Data cloud** holds the publicly available RDF data on the Web, linked by URIs
- April 2017: 9,960 datasets, more than 149 billion facts, more than 800 million links
- The **BBC** was an early user: its music pages pull data from Wikipedia, MusicBrainz, Last.fm and Discogs
- No screen scraping and no special APIs, just simple HTTP requests, and the data stays up to date without manual work

## Five stars for open data
**Linked Open Data** is Linked Data published under an open licence. Tim Berners-Lee's star rating shows how far a dataset has come:

<div class="figure" markdown="0">
<svg viewBox="0 0 640 296" role="img" aria-label="Tim Berners-Lee's five-star rating for Linked Open Data" style="width:100%;max-width:640px;font-family:Inter,system-ui,sans-serif">
<text x="130" y="44" text-anchor="end" font-size="18" fill="#A32D2D">★</text>
<rect x="144" y="16" width="486" height="48" rx="9" fill="#EEEDFE" stroke="#7F77DD"/><text x="158" y="36" font-size="15" font-weight="600" fill="#26215C">Open licence</text><text x="158" y="54" font-size="13" fill="#3C3489">on the Web in any format, even a scanned image of a table</text>
<text x="130" y="100" text-anchor="end" font-size="18" fill="#A32D2D">★★</text>
<rect x="144" y="72" width="486" height="48" rx="9" fill="#EEEDFE" stroke="#7F77DD"/><text x="158" y="92" font-size="15" font-weight="600" fill="#26215C">Machine-readable structured data</text><text x="158" y="110" font-size="13" fill="#3C3489">for example an Excel sheet instead of a scanned table</text>
<text x="130" y="156" text-anchor="end" font-size="18" fill="#A32D2D">★★★</text>
<rect x="144" y="128" width="486" height="48" rx="9" fill="#EEEDFE" stroke="#7F77DD"/><text x="158" y="148" font-size="15" font-weight="600" fill="#26215C">Non-proprietary format</text><text x="158" y="166" font-size="13" fill="#3C3489">for example CSV instead of Excel</text>
<text x="130" y="212" text-anchor="end" font-size="18" fill="#A32D2D">★★★★</text>
<rect x="144" y="184" width="486" height="48" rx="9" fill="#EEEDFE" stroke="#7F77DD"/><text x="158" y="204" font-size="15" font-weight="600" fill="#26215C">Open W3C standards</text><text x="158" y="222" font-size="13" fill="#3C3489">RDF and SPARQL, with URIs so people can point at your data</text>
<text x="130" y="268" text-anchor="end" font-size="18" fill="#A32D2D">★★★★★</text>
<rect x="144" y="240" width="486" height="48" rx="9" fill="#534AB7" stroke="#534AB7"/><text x="158" y="260" font-size="15" font-weight="600" fill="#fff">Linked to other people's data</text><text x="158" y="278" font-size="13" fill="#EEEDFE">the links give your data context</text>
</svg>
</div>

Each star includes all the ones before it.

> **My view:** The real win is maintenance: the BBC linked to data that others keep current, instead of updating its pages by hand every day.

## From the lecture
- The Web's three parts: **URL** to identify, **HTTP** to communicate, **HTML** to represent; together they make up the Web as we know it
- In the Web of Data there are no fixed HTML pages: a **personal assistant** collects, filters and combines data into a "virtual web page" from your own template
- In the traditional Web, reaching a database behind a web server needs a second protocol and a **web API**; no two APIs look alike
- **Screen scraping** breaks whenever a site changes its design; Linked Data avoids that
- Tim Berners-Lee invented both the Web and the Semantic Web; lecture 2 moves on to basic semantic technologies

## Sources
Knowledge Graphs (openHPI 2020), Lecture 1.6 (slides and video), Prof. Harald Sack and Dr. Mehwish Alam · Tim Berners-Lee, [Linked Data](https://www.w3.org/DesignIssues/LinkedData.html), 2006 · Tim Berners-Lee, *The World Wide Web: A very short personal history*, 1998 · Y. Raimond et al., *Case Study: Use of Semantic Web Technologies on the BBC Web Sites*, W3C, 2010 · [The Linked Open Data Cloud](https://lod-cloud.net/)
