# Business Capability Engine

**Page:** LN-019 · **Status:** Historical baseline / current source not inspected

[Home](Home) · [Status tracker](LN-044-Implementation-Status-Tracker)

## Technical reference

BusinessCapability defines a tenant-owned operation; AgentBusinessCapability grants explicit assignment. Historical supported combination: Query / Sql. Demonstrated get_order_status query:

```sql
SELECT "OrderNumber", "Status", "Carrier", "ExpectedDelivery" FROM "Orders" WHERE "OrderNumber" = @orderNumber;
```

`orderNumber` is a required string. Example is historical, not production DDL.

## Maintenance

Update with source paths, commit SHA and verification evidence when available. See [Verification Evidence Register](LN-048-Verification-Evidence-Register).
