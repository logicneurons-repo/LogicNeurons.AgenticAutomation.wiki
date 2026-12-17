# Secrets Management

**Page:** LN-036 · **Status:** Historical baseline / current source not inspected

[Home](Home) · [Status tracker](LN-044-Implementation-Status-Tracker)

## Technical reference

Historical ISecretProvider and ConfigurationSecretProvider separate connector secret references from nonsecret JSON. Use local user secrets or environment configuration for development and a managed vault for production. Never publish keys, passwords or connection strings containing credentials.

## Maintenance

Update with source paths, commit SHA and verification evidence when available. See [Verification Evidence Register](LN-048-Verification-Evidence-Register).
