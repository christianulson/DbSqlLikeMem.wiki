Language: English | [Português (Brasil)](ADO.NET-and-Dapper.pt-BR)

# ADO.NET and Dapper

DbSqlLikeMem stays on the standard `DbConnection` surface so you can test data access code with familiar ADO.NET patterns and keep Dapper flows readable.

## When to start here

Use this page when you want to:

- write repository tests over a mocked provider connection,
- execute SQL through commands, transactions, readers, or Dapper,
- add interception without changing the consumer library,
- keep your test setup close to the way production code already talks to the database.

## Basic ADO.NET flow

```csharp
using DbSqlLikeMem.Sqlite;

var db = new SqliteDbMock();
var users = db.AddTable("Users");
users.AddColumn("Id", DbType.Int32, false, identity: true);
users.AddColumn("Name", DbType.String, false);

using var connection = new SqliteConnectionMock(db);
connection.Open();

using var command = connection.CreateCommand();
command.CommandText = "insert into Users (Name) values ('Ana')";
command.ExecuteNonQuery();
```

Use raw ADO.NET when your test needs direct control over commands, transactions, parameters, readers, or savepoints.

## Basic Dapper flow

```csharp
using DbSqlLikeMem.Sqlite;
using Dapper;

var db = new SqliteDbMock();
using var connection = new SqliteConnectionMock(db);
connection.Open();

var rows = connection.Query<(int Id, string Name)>(
    "select Id, Name from Users where Id = @id",
    new { id = 1 }).ToList();
```

Use Dapper when your production code already depends on it or when you want concise tests around query and mapping behavior.

## Compact factory-based setup

```csharp
var (db, connection) = DbMockConnectionFactory.CreateSqliteWithTables(
    d => d.AddTable("Users",
        [new Col("Id", DataTypeDef.Int32()), new Col("Name", DataTypeDef.String())],
        [new Dictionary<int, object?> { [0] = 1, [1] = "Ana" }]));

connection.Open();
```

Use the factory when you want a short setup inside a test and do not need a larger fixture abstraction.

## Add interception without changing Dapper usage

```csharp
using Dapper;

var recorder = new RecordingDbConnectionInterceptor();
using var connection = new SqliteConnectionMock(new SqliteDbMock())
    .WithInterceptors(recorder);

connection.Open();
var rows = connection.Query<int>("select 1").ToList();
```

The interception wrappers stay on `DbConnection`, so Dapper keeps working on top of the wrapped connection.

For a guided example of this flow, see [Dapper and Interception Walkthrough](Dapper-and-Interception-Walkthrough).

## Transactions and volatile state

Use the same mock connection for transaction-sensitive tests:

- `BeginTransaction()` for transactional flows
- `CreateSavepoint(...)`, `RollbackToSavepoint(...)`, and `ReleaseSavepoint(...)` for savepoint scenarios
- `db.ResetVolatileData()` when you want to keep the schema but clear rows and reset identity state
- `connection.ResetAllVolatileData()` when you also need to clear connection-scoped temporary state and invalidate savepoints

## A practical default

A strong default for application teams is:

- use provider-specific mock connections,
- keep everyday repository tests in ADO.NET or Dapper,
- add interception only in scenarios that need traceability or resilience simulation,
- keep a smaller real-database suite for final verification.

## Related pages

- [Getting Started](Getting-Started)
- [Testing Strategy](Testing-Strategy)
- [DI and Interception Setup](DI-and-Interception-Setup)
- [DbConnection Interception](DbConnection-Interception)
- [Dapper and Interception Walkthrough](Dapper-and-Interception-Walkthrough)
- [Transactions and Volatile Data](Transactions-and-Volatile-Data)
- [ORM and Test Integrations](ORM-and-Test-Integrations)