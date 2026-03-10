Language: English | [Português (Brasil)](ADO.NET-and-Dapper.pt-BR)

# ADO.NET and Dapper

DbSqlLikeMem stays on the standard `DbConnection` surface so you can write tests with familiar ADO.NET patterns and keep Dapper flows readable.

## Common usage pattern

```csharp
using DbSqlLikeMem.Sqlite;
using Dapper;

var db = new SqliteDbMock();
using var connection = new SqliteConnectionMock(db);
connection.Open();

var rows = connection.Query("select 1 as Id").ToList();
```

## Supported today

- Provider-specific connection, command, reader, and transaction mocks
- Fluent schema definition and data seeding
- Query execution through standard ADO.NET APIs
- Dapper-friendly usage over the same mocked connection surface
- Deterministic setup for repository and service tests

## Recommended flow

- Define the tables or schema you need for the scenario.
- Open the mock connection just as you would with the real provider.
- Execute SQL through raw ADO.NET or Dapper.
- Add [DbConnection Interception](DbConnection-Interception) when you need tracing, logging, resilience simulation, or diagnostics around the connection lifecycle.

## Related pages

- [Getting Started](Getting-Started)
- [DbConnection Interception](DbConnection-Interception)
- [Diagnostics and Execution Plans](Diagnostics-and-Execution-Plans)
- [ORM and Test Integrations](ORM-and-Test-Integrations)