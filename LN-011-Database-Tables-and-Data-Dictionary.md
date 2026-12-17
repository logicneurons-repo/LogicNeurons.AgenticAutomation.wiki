# Database Tables and Data Dictionary

**Page:** LN-011 · **Status:** Historical baseline / current source not inspected

[Home](Home) · [Status tracker](LN-044-Implementation-Status-Tracker)

## Technical reference

Historical logical entities: Tenant, Agent, Tool, AgentTool, AgentRun, AgentRunStep, Connector, ConnectorConfiguration, Conversation, ConversationMessage, BusinessCapability, BusinessCapabilityParameter, AgentBusinessCapability. AgentRun tracks input/output, status, iterations, tools, timing and cost. Capability fields include TenantId, ConnectorId, Name, DisplayName, Description, CapabilityType, ExecutionType, ExecutionDefinition, RequiresApproval, IsActive and Parameters. Exact types, nullability and table names remain unverified.

## Maintenance

Update with source paths, commit SHA and verification evidence when available. See [Verification Evidence Register](LN-048-Verification-Evidence-Register).
