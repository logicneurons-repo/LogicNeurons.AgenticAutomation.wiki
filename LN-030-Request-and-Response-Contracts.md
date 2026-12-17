# Request and Response Contracts

**Page:** LN-030 · **Status:** Historical baseline / current source not inspected

[Home](Home) · [Status tracker](LN-044-Implementation-Status-Tracker)

## Technical reference

Historical agent run request:
```json
{"message":"What is the status of order ORD-1002?"}
```
Response fields: runId, agentId, agentName, response, iterations, toolsUsed. Exact types, HTTP status codes and error contracts require current OpenAPI export.

## Maintenance

Update with source paths, commit SHA and verification evidence when available. See [Verification Evidence Register](LN-048-Verification-Evidence-Register).
