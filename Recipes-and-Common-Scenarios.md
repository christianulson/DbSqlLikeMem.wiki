Language: English | [Português (Brasil)](Recipes-and-Common-Scenarios.pt-BR)

# Recipes and Common Scenarios

This page collects short, high-value patterns you can copy into real test suites.

## Create `DbMock` and `DbConnection` in one call

```csharp
var (db, connection) = DbMockConnectionFactory.CreateSqliteWithTables(
    d => d.AddTable("Users",
        [new Col("Id", DataTypeDef.Int32()), new Col("Name", DataTypeDef.String())],
        [new Dictionary<int, object?> { [0] = 1, [1] = "Ana" }]));

connection.Open();
```

Use this when you want a compact setup for a test that does not need a long fixture builder.

## Add recording and logging around the same connection

```csharp
using var intercepted = connection.WithInterception(options =>
{
    options.UseRecording();
    options.UseLogging(Console.WriteLine);
});
```

Use this when you want to keep the same SQL test flow but also capture connection, command, and transaction events.

## Reset volatile state between test cases

```csharp
var db = new SqliteDbMock();
var users = db.AddTable("users");
users.AddColumn("id", DbType.Int32, false, identity: true);
users.AddColumn("name", DbType.String, false);

// ... test setup and execution ...

db.ResetVolatileData();
```

Use `db.ResetVolatileData()` when you want to clear rows and reset identity values while keeping the table definitions.

## Reset the whole connection-side volatile state

```csharp
using var connection = new SqliteConnectionMock(db);
connection.Open();

using var tx = connection.BeginTransaction();
connection.CreateSavepoint("sp_reset");

connection.ResetAllVolatileData();
```

Use `connection.ResetAllVolatileData()` when you want to clear volatile rows, reset identity values, remove connection-scoped temporary tables, and invalidate active savepoints in one operation.

## Export and replay a schema snapshot

```csharp
using var sourceConnection = new SqliteConnectionMock(sourceDb);
var json = sourceConnection.ExportSchemaSnapshotJson();

using var targetConnection = new SqliteConnectionMock(targetDb);
targetConnection.ImportSchemaSnapshot(json, ensureCompatibility: true);
```

Use this when you want deterministic fixture bootstrap without re-declaring the whole structure manually.

## Save a schema snapshot to a file

```csharp
sourceConnection.ExportSchemaSnapshotToFile(path);
targetConnection.ImportSchemaSnapshotFromFile(path, ensureCompatibility: true);
```

Use the file-based helpers when your team wants reusable snapshot artifacts in local or CI workflows.

## Capture debug traces without rerunning SQL

```csharp
connection.DebugSqlBatch("SELECT 1 AS Id; SELECT 2 AS Id;");

var batchText = connection.GetDebugTraceSnapshotText();
var lastTraceJson = connection.GetLastDebugTraceSnapshotJson();
```

Use the trace snapshot APIs when you want to inspect what already happened instead of executing more SQL just to produce diagnostics.

## Related pages

- [Getting Started](Getting-Started)
- [Transactions and Volatile Data](Transactions-and-Volatile-Data)
- [Schema Snapshots and Replay](Schema-Snapshots-and-Replay)
- [FAQ and Troubleshooting](FAQ-and-Troubleshooting)