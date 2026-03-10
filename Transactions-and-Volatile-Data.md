Language: English | [Português (Brasil)](Transactions-and-Volatile-Data.pt-BR)

# Transactions and Volatile Data

DbSqlLikeMem is designed to keep test setup deterministic even when your scenarios use transactions, savepoints, identity values, and temporary tables.

## Two reset levels

### Database-level reset

Use `db.ResetVolatileData(...)` when you want to:

- clear rows from regular tables
- reset identity counters
- keep table definitions in place
- optionally preserve or clear rows from global temporary tables

### Connection-level reset

Use `connection.ResetAllVolatileData()` when you want to:

- clear volatile rows from the backing database
- clear rows from global temporary tables while preserving definitions
- remove connection-scoped temporary tables
- invalidate active transactions and savepoints
- reset connection-side volatile state in one step

## Practical expectations

- Connection-scoped temporary tables are session-scoped and should not be treated as database-global fixtures.
- `db.ResetVolatileData(...)` does not wipe connection-scoped temporary tables.
- `connection.ResetAllVolatileData()` invalidates active savepoints by clearing the current transaction state.
- Closing a connection clears session state such as active transaction state and connection-scoped temporary tables.

## Example: preserve global temporary rows first, clear them later

```csharp
db.ResetVolatileData(includeGlobalTemporaryTables: false);
// global temporary table rows are preserved here

db.ResetVolatileData(includeGlobalTemporaryTables: true);
// global temporary table rows are now cleared
```

## Example: reset after a savepoint-based scenario

```csharp
using var transaction = connection.BeginTransaction();
connection.CreateSavepoint("sp_reset");

connection.ResetAllVolatileData();
```

After that reset, your test should treat the transaction flow as ended and start a new one if needed.

## Related pages

- [Recipes and Common Scenarios](Recipes-and-Common-Scenarios)
- [Providers and Compatibility](Providers-and-Compatibility)
- [Limitations and Known Gaps](Limitations-and-Known-Gaps)