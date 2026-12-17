# Entity Relationship Diagrams

**Page:** LN-010 · **Status:** Historical baseline / current source not inspected

[Home](Home) · [Status tracker](LN-044-Implementation-Status-Tracker)

## Technical reference

Conceptual ER diagram (not physical DDL).

```mermaid
erDiagram
 TENANT ||--o{ AGENT : owns
 TENANT ||--o{ CONNECTOR : owns
 CONNECTOR ||--o{ BUSINESS_CAPABILITY : supports
 BUSINESS_CAPABILITY ||--o{ CAPABILITY_PARAMETER : defines
 AGENT ||--o{ AGENT_TOOL : assigned
 TOOL ||--o{ AGENT_TOOL : linked
 AGENT ||--o{ AGENT_BUSINESS_CAPABILITY : assigned
 BUSINESS_CAPABILITY ||--o{ AGENT_BUSINESS_CAPABILITY : linked
 AGENT ||--o{ AGENT_RUN : executes
 AGENT_RUN ||--o{ AGENT_RUN_STEP : records
 CONVERSATION ||--o{ CONVERSATION_MESSAGE : contains
```

## Maintenance

Update with source paths, commit SHA and verification evidence when available. See [Verification Evidence Register](LN-048-Verification-Evidence-Register).
