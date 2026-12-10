# Governance and agent access

**In one line:** the question isn't agents or no agents — it's whose identity they use, what they see, where the model runs, and what's logged.

```mermaid
flowchart LR
  T1["1. Metadata only"] --> T2["2. Model inside<br/>firm boundary"] --> T3["3. Masked or<br/>aggregated data"] --> T4["4. Human approves<br/>actions"]
```

## Key points
- Keep row and column policies at the source (Unity Catalog, Horizon)
- Query as the actual user; never one powerful service account
- Middle layer adds only business permissions (who approves what)
- Platform-native (Cortex, Genie) is often the pragmatic choice
- Risks: prompt injection, leaks into logs, over-broad permissions

## My view
Regulated firms can adopt agents safely by tiering access, not banning it.

*Last reviewed: 2026-12-09*
