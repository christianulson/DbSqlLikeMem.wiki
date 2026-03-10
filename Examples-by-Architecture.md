Language: English | [Português (Brasil)](Examples-by-Architecture.pt-BR)

# Examples by Architecture

This page groups common DbSqlLikeMem usage patterns by application architecture so teams can find a starting point closer to the way the codebase is organized.

## Repository plus Dapper

Use this when repositories issue direct SQL through Dapper and you want concise tests.

```csharp
using Dapper;

var (db, connection) = DbMockConnectionFactory.CreateSqliteWithTables(
    d => d.AddTable("Users",
        [new Col("Id", DataTypeDef.Int32()), new Col("Name", DataTypeDef.String())],
        [new Dictionary<int, object?> { [0] = 1, [1] = "Ana" }]));

connection.Open();
var user = connection.QuerySingle<(int Id, string Name)>("select Id, Name from Users where Id = @id", new { id = 1 });
```

## Service plus explicit transaction

Use this when the application service coordinates multiple commands and transaction boundaries.

```csharp
using var connection = new SqliteConnectionMock(new SqliteDbMock());
connection.Open();

using var tx = connection.BeginTransaction();
connection.CreateSavepoint("before_update");

// run service logic here

connection.RollbackToSavepoint("before_update");
```

## CQRS query handler

Use this when a query handler only needs a small read model and deterministic seeded rows.

- Seed only the tables needed for the handler.
- Keep the SQL projection close to the test.
- Assert mapping and ordering behavior in the same scenario.

## Background job or import pipeline

Use this when a batch flow depends on a larger structure that is expensive to rebuild in every test.

- Export a reusable schema snapshot.
- Import the snapshot in the job fixture.
- Reset volatile data between test cases.

## DI-based host or integration-style test

Use this when the application resolves connections through DI or a factory.

- Register built-in interceptors with `AddDbInterception*` helpers.
- Register an interception-aware factory with `AddDbInterceptionConnectionFactory(...)`.
- Keep recording or logging enabled only in fixtures that need the extra signals.

## Good architectural defaults

- Keep setup small and local for repository-level tests.
- Move repeated structures into fixtures or snapshots for batch and workflow tests.
- Reserve real-provider coverage for production-critical infrastructure paths.

## Related pages

- [ADO.NET and Dapper](ADO.NET-and-Dapper)
- [Testing Strategy](Testing-Strategy)
- [DI and Interception Setup](DI-and-Interception-Setup)
- [Schema Snapshots and Replay](Schema-Snapshots-and-Replay)
- [Migration from Real DB Tests](Migration-from-Real-DB-Tests)