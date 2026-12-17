# High-Level System Architecture

**Page:** LN-004 · **Status:** Historical baseline / current source not inspected

[Home](Home) · [Status tracker](LN-044-Implementation-Status-Tracker)

## Technical reference

Historical architecture: modular monolith with clean boundaries.

```mermaid
flowchart TD
 Client --> API --> Application --> Domain
 Application --> AI[AI provider abstraction]
 Application --> Tools[Tool registry]
 Application --> Infra[Infrastructure adapters]
 Infra --> PG[(PostgreSQL)]
 Tools --> Connector[Connector executor]
 Connector --> External[(Business database)]
```

## Maintenance

Update with source paths, commit SHA and verification evidence when available. See [Verification Evidence Register](LN-048-Verification-Evidence-Register).
