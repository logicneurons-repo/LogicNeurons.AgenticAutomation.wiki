# Complete API Reference

**Page:** LN-029 · **Status:** Historical baseline / current source not inspected

[Home](Home) · [Status tracker](LN-044-Implementation-Status-Tracker)

## Technical reference

Historical API inventory; verify against current Swagger/OpenAPI before release.

| Resource | Methods and paths |
|---|---|
| Agents | GET/POST `/api/agents`; GET `/api/agents/{id}`; POST `/api/agents/{id}/run`; POST `/api/agents/{agentId}/tools/{toolId}`; POST `/api/agents/{agentId}/capabilities/{capabilityId}` |
| Tools | GET/POST `/api/tools`; GET `/api/tools/{id}`; POST `/api/tools/{toolName}/execute` |
| Tenants | GET/POST `/api/tenants`; GET `/api/tenants/{id}` |
| Connectors | GET `/api/connectors?tenantId=...`; GET `/api/connectors/{id}`; POST `/api/connectors` |
| Conversations | GET `/api/conversations/{id}`; GET `/api/conversations?tenantId=...`; POST `/api/conversations`; POST `/api/conversations/{id}/messages` |
| Capabilities | GET `/api/businesscapabilities?tenantId=...`; GET `/api/businesscapabilities/{id}`; POST `/api/businesscapabilities`; PUT `/api/businesscapabilities/{id}`; POST `/api/businesscapabilities/{id}/execute` |

## Maintenance

Update with source paths, commit SHA and verification evidence when available. See [Verification Evidence Register](LN-048-Verification-Evidence-Register).
