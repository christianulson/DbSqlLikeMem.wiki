Language: English | [Português (Brasil)](Snapshot-Fixture-in-CI.pt-BR)

# Snapshot Fixture in CI

This walkthrough is for teams that want reusable fixture structure in CI without rebuilding a large schema in every test case.

## What this walkthrough solves

- Keep structural setup consistent across many tests.
- Reduce repeated schema-building code.
- Pair snapshot reuse with volatile-data reset for fast CI feedback.

## Step 1: export the schema snapshot once

```csharp
using var sourceConnection = new SqliteConnectionMock(sourceDb);
var json = sourceConnection.ExportSchemaSnapshotJson();
```

If your team prefers file-based artifacts, use `ExportSchemaSnapshotToFile(path)`.

## Step 2: import the snapshot in the fixture

```csharp
using var targetConnection = new SqliteConnectionMock(targetDb);
targetConnection.ImportSchemaSnapshot(json, ensureCompatibility: true);
```

Strict compatibility mode is useful when the fixture should fail fast if the provider or simulated-version expectations do not match.

## Step 3: keep test data local and reset between cases

```csharp
targetDb.ResetVolatileData();
```

Use `db.ResetVolatileData()` when the schema should stay intact and only the mutable test state should be cleared.

## Step 4: use full reset only when connection-scoped temporary state matters

```csharp
targetConnection.ResetAllVolatileData();
```

Use this only when the fixture also needs to clear connection-scoped temporary tables, active transaction state, or savepoints.

## CI-friendly pattern

- Build or export the structure once per fixture.
- Import the same snapshot into fresh mock databases or fixture instances.
- Reset volatile data between cases.
- Keep heavy diagnostics off unless the CI failure needs extra context.

## When not to use this pattern

- The test only needs a tiny schema and inline setup is clearer.
- The scenario validates migration or infrastructure behavior that belongs on the real provider.
- The fixture changes shape so often that a snapshot becomes harder to maintain than local setup.

## Related pages

- [Schema Snapshots and Replay](Schema-Snapshots-and-Replay)
- [Performance of Test Suites](Performance-of-Test-Suites)
- [Migration from Real DB Tests](Migration-from-Real-DB-Tests)
- [Transactions and Volatile Data](Transactions-and-Volatile-Data)
- [Examples by Architecture](Examples-by-Architecture)