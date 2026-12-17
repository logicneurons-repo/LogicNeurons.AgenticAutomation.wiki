# Dependency Injection and Configuration

**Page:** LN-031 · **Status:** Historical baseline / current source not inspected

[Home](Home) · [Status tracker](LN-044-Implementation-Status-Tracker)

## Technical reference

Historical DI entry points AddApplication and AddInfrastructure; registrations include IAIService, tool registry, cache and repositories. ConfigurationSecretProvider resolves ConnectorSecrets references. Example reference `dev/demo-postgresql`; do not store real credentials in wiki. Exact Program.cs registrations require inspection.

## Maintenance

Update with source paths, commit SHA and verification evidence when available. See [Verification Evidence Register](LN-048-Verification-Evidence-Register).
