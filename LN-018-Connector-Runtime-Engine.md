# Connector Runtime Engine

**Page:** LN-018 · **Status:** Historical baseline / current source not inspected

[Home](Home) · [Status tracker](LN-044-Implementation-Status-Tracker)

## Technical reference

IConnectorExecutor and IConnectorExecutorRegistry route execution. PostgreSqlConnectorExecutor checks ownership, active status and type, resolves secret references, executes parameterized SQL and returns rows, affected rows, error and duration. Historical timeout: 30 seconds. Current limits require verification.

## Maintenance

Update with source paths, commit SHA and verification evidence when available. See [Verification Evidence Register](LN-048-Verification-Evidence-Register).
