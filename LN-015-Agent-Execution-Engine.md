# Agent Execution Engine

**Page:** LN-015 · **Status:** Historical baseline / current source not inspected

[Home](Home) · [Status tracker](LN-044-Implementation-Status-Tracker)

## Technical reference

AgentExecutionService loads active agent, assigned native tools and dynamic capability tools; creates a run, invokes IAIService and persists completion or failure.

```mermaid
sequenceDiagram
 participant API
 participant Engine as AgentExecutionService
 participant AI as IAIService
 participant Tool as Tool registry
 API->>Engine: Run request
 Engine->>AI: Message and allowed tools
 AI->>Tool: Requested tool
 Tool-->>AI: Result
 AI-->>Engine: Final response
 Engine-->>API: Run response
```

## Maintenance

Update with source paths, commit SHA and verification evidence when available. See [Verification Evidence Register](LN-048-Verification-Evidence-Register).
