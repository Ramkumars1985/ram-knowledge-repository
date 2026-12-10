# Learning plan

**In one line:** learn domain and modeling together; publish one output every 4 weeks.

## First output: security master, identifiers over time (4 weeks, 1 hr/day)
```mermaid
flowchart LR
  W1["Wk 1<br/>Learn identifiers"] --> W2["Wk 2<br/>Model it"] --> W3["Wk 3<br/>Map to FIBO + FIGI"] --> W4["Wk 4<br/>Write it up"]
```
- **Wk 1:** CUSIP, ISIN, SEDOL, FIGI, ticker, LEI — who issues each, what it identifies
- **Wk 2:** Issuer, Instrument, Listing, Identifier (valid from/to), Corporate Action
- **Test cases:** FB→META, dual listing, merger, an ETF
- **Wk 3:** rebuild in Protégé, map to FIBO Securities + OMG FIGI, log gaps
- **Wk 4:** "Security master is a time problem" + diagram + gap list

## Monthly loop after that
Pick topic → learn domain → model → compare to a standard → write.

## My view
Security master is public reference data: the safest first domain for AI agents.

## Open questions
- Which identifier changes does FIBO model well?

*Last reviewed: 2026-12-09*
