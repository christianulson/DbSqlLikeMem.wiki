Language: English | [Português (Brasil)](DotNet-Fiddle-Quick-Start.pt-BR)

# DotNet Fiddle Quick Start

This page shows how to try DbSqlLikeMem in the browser with .NET Fiddle so customers, testers, and teammates can validate SQL-oriented code without installing a real database.

Use these fiddles for quick tests, local validation, onboarding, and demos. They do not replace production databases or release validation against the real provider.
link: [.NET Fiddle](https://dotnetfiddle.net/)

## Prerequisites

Before pasting a sample into .NET Fiddle:

1. Choose the `Console` template.
2. Prefer the `.NET 8` compiler when it is available.
3. Add the core package and one provider package through NuGet, or keep the `@nuget` directives shown below.

Each sample on this page uses:

- `DbSqlLikeMem`
- One provider package such as `DbSqlLikeMem.SqlServer`

## Common base example

The pattern is the same for every provider:

1. Add the core package.
2. Add the provider package.
3. Create the provider `DbMock`.
4. Create a table.
5. Insert data.
6. Query data.
7. Print the result with `Console.WriteLine`.

This compact example uses SQLite because it is the smallest setup:

```csharp
// @nuget: DbSqlLikeMem
// @nuget: DbSqlLikeMem.Sqlite

using System;
using System.Data;
using DbSqlLikeMem.Sqlite;

var db = new SqliteDbMock(version: 3);
var users = db.AddTable("users");
users.AddColumn("Id", DbType.Int32, false);
users.AddColumn("Name", DbType.String, false);
users.AddPrimaryKeyIndexes("id");

using var connection = new SqliteConnectionMock(db);
connection.Open();

using var command = connection.CreateCommand();
command.CommandText = "INSERT INTO users (Id, Name) VALUES (1, 'Alice')";
command.ExecuteNonQuery();

command.CommandText = "SELECT Name FROM users WHERE Id = 1";
Console.WriteLine(command.ExecuteScalar());

connection.DebugSql("SELECT Name FROM users WHERE Id = 1");
Console.WriteLine(connection.LastExecutionPlan);
Console.WriteLine("Metrics:" + System.Text.Json.JsonSerializer.Serialize(connection.Metrics, new System.Text.Json.JsonSerializerOptions{ WriteIndented = true}));
Console.WriteLine("LastDebugTrace:" + System.Text.Json.JsonSerializer.Serialize(connection.LastDebugTrace, new System.Text.Json.JsonSerializerOptions{ WriteIndented = true}));
```

The extra `DebugSql(...)` call captures a retained runtime trace for the same query so the sample can print `LastDebugTrace` in addition to the result.

## Provider examples

### MySQL

Use `DbSqlLikeMem.MySql` when you want MySQL-flavored SQL behavior in the browser. Documentation usually refers to MySQL `8.0` and `8.4`, while the provider API uses `80` and `84`.

```csharp
// @nuget: DbSqlLikeMem
// @nuget: DbSqlLikeMem.MySql

using System;
using System.Data;
using DbSqlLikeMem.MySql;

var db = new MySqlDbMock(version: 80);
var users = db.AddTable("users");
users.AddColumn("Id", DbType.Int32, false);
users.AddColumn("Name", DbType.String, false);
users.AddPrimaryKeyIndexes("id");

using var connection = new MySqlConnectionMock(db);
connection.Open();

using var command = connection.CreateCommand();
command.CommandText = "INSERT INTO users (Id, Name) VALUES (1, 'Alice')";
command.ExecuteNonQuery();

command.CommandText = "SELECT Name FROM users WHERE Id = 1";
Console.WriteLine(command.ExecuteScalar());

connection.DebugSql("SELECT Name FROM users WHERE Id = 1");
Console.WriteLine(connection.LastExecutionPlan);
Console.WriteLine("Metrics:" + System.Text.Json.JsonSerializer.Serialize(connection.Metrics, new System.Text.Json.JsonSerializerOptions{ WriteIndented = true}));
Console.WriteLine("LastDebugTrace:" + System.Text.Json.JsonSerializer.Serialize(connection.LastDebugTrace, new System.Text.Json.JsonSerializerOptions{ WriteIndented = true}));
```

Run Exemple:
```text
Last Run:	11:42:50 am
Compile:	0.019s
Execute:	0.35s
Memory:	34.43Mb
CPU:	0.369s

```

Log run Exemple:
```text
Alice
[QUERY-TRACE-STEP-CTOR] Operator='TableScan' Ticks=1183 ElapsedMs=0.118
[QUERY-TRACE-STEP-CTOR] Operator='Filter' Ticks=474 ElapsedMs=0.047
[QUERY-TRACE-STEP-CTOR] Operator='Project' Ticks=1014 ElapsedMs=0.101
[QUERY-TRACE-CTOR] QueryType='SELECT' StatementIndex=0 StepTicks=[1183, 474, 1014] StepMs=[0.118, 0.047, 0.101] TotalTicks=2671 TotalMs=0.267
[QUERY-TRACE-CTOR] QueryType='SELECT' StatementIndex=0 StepTicks=[1183, 474, 1014] StepMs=[0.118, 0.047, 0.101] TotalTicks=2671 TotalMs=0.267
Execution Plan (mock)
- QueryType: SELECT
- EstimatedCost: 19
- FROM: users
- WHERE: Id = 1
- Projection: 1 item(s)
- InputTables: 1
- EstimatedRowsRead: 1
- ActualRows: 1
- SelectivityPct: 100.00
- RowsPerMs: 1.00
- ElapsedMs: 1
- PerformanceDisclaimer: Mock metrics are diagnostic and relative; do not use them as production performance benchmarks.
- MockRuntimeContext: metricsAreRelative:true;simulatedLatencyMs:0;dropProbability:0.0000;threadSafe:false
- PlanMetadataVersion: 1
- PlanCorrelationId: 613b61683017407fb17890bd924d7219
- PlanFlags: hasWarnings:false;hasIndexRecommendations:false
- PlanPerformanceBand: Fast
Metrics:{
  "Selects": 2,
  "Inserts": 1,
  "Updates": 0,
  "Deletes": 0,
  "NonQueryStatements": 1,
  "NonQueryParseCacheHits": 0,
  "NonQueryParseCacheMisses": 1,
  "IndexLookups": 0,
  "IndexHints": {},
  "TableHints": {
    "users": 2
  },
  "NonQueryHandlerHits": {
    "AstDmlNonQueryCommandHandler": 1
  },
  "NonQueryHandlerElapsedTicks": {
    "AstDmlNonQueryCommandHandler": 612362
  },
  "NonQueryHandlerFailures": {},
  "NonQueryExceptions": 0,
  "NonQueryUnhandledStatements": 0,
  "ReaderProcessedStatements": 2,
  "ReaderControlStatements": 0,
  "ReaderCallStatements": 0,
  "ReaderStoredProcedureStatements": 0,
  "ReaderResultTables": 2,
  "ReaderRowsReturned": 2,
  "ReaderWithoutSelectErrors": 0,
  "ReaderQueryTypeHits": {
    "SqlSelectQuery": 2
  },
  "BatchNonQueryCommands": 0,
  "BatchReaderCommands": 0,
  "BatchScalarCommands": 0,
  "BatchReaderFallbackToNonQuery": 0,
  "BatchMaterializations": 0,
  "BatchResultTables": 0,
  "BatchRowsReturned": 0,
  "BatchExceptions": 0,
  "BatchCancellations": 0,
  "BatchEmptyNonQueryExecutions": 0,
  "BatchEmptyReaderExecutions": 0,
  "BatchEmptyScalarExecutions": 0,
  "BatchCommandTypeHits": {},
  "BatchPhaseFailures": {},
  "BatchPhaseCancellations": {},
  "BatchPhaseElapsedTicks": {},
  "Elapsed": "00:00:00.2751216"
}
LastDebugTrace:{
  "QueryType": "SELECT",
  "Steps": [
    {
      "Operator": "TableScan",
      "InputRows": 1,
      "OutputRows": 1,
      "ExecutionTime": "00:00:00.0001183",
      "Details": "users"
    },
    {
      "Operator": "Filter",
      "InputRows": 1,
      "OutputRows": 1,
      "ExecutionTime": "00:00:00.0000474",
      "Details": "Id = 1"
    },
    {
      "Operator": "Project",
      "InputRows": 1,
      "OutputRows": 1,
      "ExecutionTime": "00:00:00.0001014",
      "Details": "columns=1;items=Name"
    }
  ],
  "StatementIndex": 0,
  "SqlText": "SELECT Name FROM users WHERE Id = 1",
  "TotalExecutionTime": "00:00:00.0002671",
  "MaxInputRows": 1,
  "MaxOutputRows": 1,
  "OperatorSignature": "TableScan -\u003E Filter -\u003E Project",
  "FirstOperator": "TableScan",
  "LastOperator": "Project",
  "OperatorCounts": "Filter:1;Project:1;TableScan:1",
  "SlowestOperator": "TableScan",
  "SlowestStepIndex": 0,
  "SlowestStepDetails": "users",
  "FastestOperator": "Filter",
  "FastestStepIndex": 1,
  "FastestStepDetails": "Id = 1",
  "WidestOperator": "TableScan",
  "WidestStepIndex": 0,
  "WidestStepDetails": "users",
  "NarrowestOperator": "TableScan",
  "NarrowestStepIndex": 0,
  "NarrowestStepDetails": "users"
}
```

### SQL Server

Use `DbSqlLikeMem.SqlServer` for T-SQL-oriented tests and quick repository checks.

```csharp
// @nuget: DbSqlLikeMem
// @nuget: DbSqlLikeMem.SqlServer

using System;
using System.Data;
using DbSqlLikeMem.SqlServer;

var db = new SqlServerDbMock(version: 2022);
var users = db.AddTable("users");
users.AddColumn("Id", DbType.Int32, false);
users.AddColumn("Name", DbType.String, false);
users.AddPrimaryKeyIndexes("id");

using var connection = new SqlServerConnectionMock(db);
connection.Open();

using var command = connection.CreateCommand();
command.CommandText = "INSERT INTO users (Id, Name) VALUES (1, 'Alice')";
command.ExecuteNonQuery();

command.CommandText = "SELECT Name FROM users WHERE Id = 1";
Console.WriteLine(command.ExecuteScalar());

connection.DebugSql("SELECT Name FROM users WHERE Id = 1");
Console.WriteLine(connection.LastExecutionPlan);
Console.WriteLine("Metrics:" + System.Text.Json.JsonSerializer.Serialize(connection.Metrics, new System.Text.Json.JsonSerializerOptions{ WriteIndented = true}));
Console.WriteLine("LastDebugTrace:" + System.Text.Json.JsonSerializer.Serialize(connection.LastDebugTrace, new System.Text.Json.JsonSerializerOptions{ WriteIndented = true}));
```

### SQL Azure

Use `DbSqlLikeMem.SqlAzure` when you want SQL Azure compatibility levels without external infrastructure. The example below uses compatibility level `160`, which maps to the SQL Server 2022 family in the current mock.

```csharp
// @nuget: DbSqlLikeMem
// @nuget: DbSqlLikeMem.SqlAzure

using System;
using System.Data;
using DbSqlLikeMem.SqlAzure;

var db = new SqlAzureDbMock(version: 160);
var users = db.AddTable("users");
users.AddColumn("Id", DbType.Int32, false);
users.AddColumn("Name", DbType.String, false);
users.AddPrimaryKeyIndexes("id");

using var connection = new SqlAzureConnectionMock(db);
connection.Open();

using var command = connection.CreateCommand();
command.CommandText = "INSERT INTO users (Id, Name) VALUES (1, 'Alice')";
command.ExecuteNonQuery();

command.CommandText = "SELECT Name FROM users WHERE Id = 1";
Console.WriteLine(command.ExecuteScalar());

connection.DebugSql("SELECT Name FROM users WHERE Id = 1");
Console.WriteLine(connection.LastExecutionPlan);
Console.WriteLine("Metrics:" + System.Text.Json.JsonSerializer.Serialize(connection.Metrics, new System.Text.Json.JsonSerializerOptions{ WriteIndented = true}));
Console.WriteLine("LastDebugTrace:" + System.Text.Json.JsonSerializer.Serialize(connection.LastDebugTrace, new System.Text.Json.JsonSerializerOptions{ WriteIndented = true}));
```

### Oracle

Use `DbSqlLikeMem.Oracle` for quick Oracle-oriented validation flows. The sample below uses version `23`.

```csharp
// @nuget: DbSqlLikeMem
// @nuget: DbSqlLikeMem.Oracle

using System;
using System.Data;
using DbSqlLikeMem.Oracle;

var db = new OracleDbMock(version: 23);
var users = db.AddTable("users");
users.AddColumn("Id", DbType.Int32, false);
users.AddColumn("Name", DbType.String, false);
users.AddPrimaryKeyIndexes("id");

using var connection = new OracleConnectionMock(db);
connection.Open();

using var command = connection.CreateCommand();
command.CommandText = "INSERT INTO users (Id, Name) VALUES (1, 'Alice')";
command.ExecuteNonQuery();

command.CommandText = "SELECT Name FROM users WHERE Id = 1";
Console.WriteLine(command.ExecuteScalar());

connection.DebugSql("SELECT Name FROM users WHERE Id = 1");
Console.WriteLine(connection.LastExecutionPlan);
Console.WriteLine("Metrics:" + System.Text.Json.JsonSerializer.Serialize(connection.Metrics, new System.Text.Json.JsonSerializerOptions{ WriteIndented = true}));
Console.WriteLine("LastDebugTrace:" + System.Text.Json.JsonSerializer.Serialize(connection.LastDebugTrace, new System.Text.Json.JsonSerializerOptions{ WriteIndented = true}));
```

### PostgreSQL (Npgsql)

Use `DbSqlLikeMem.Npgsql` for PostgreSQL-style tests with the Npgsql provider surface. The sample below uses version `17`.

```csharp
// @nuget: DbSqlLikeMem
// @nuget: DbSqlLikeMem.Npgsql

using System;
using System.Data;
using DbSqlLikeMem.Npgsql;

var db = new NpgsqlDbMock(version: 17);
var users = db.AddTable("users");
users.AddColumn("Id", DbType.Int32, false);
users.AddColumn("Name", DbType.String, false);
users.AddPrimaryKeyIndexes("id");

using var connection = new NpgsqlConnectionMock(db);
connection.Open();

using var command = connection.CreateCommand();
command.CommandText = "INSERT INTO users (Id, Name) VALUES (1, 'Alice')";
command.ExecuteNonQuery();

command.CommandText = "SELECT Name FROM users WHERE Id = 1";
Console.WriteLine(command.ExecuteScalar());

connection.DebugSql("SELECT Name FROM users WHERE Id = 1");
Console.WriteLine(connection.LastExecutionPlan);
Console.WriteLine("Metrics:" + System.Text.Json.JsonSerializer.Serialize(connection.Metrics, new System.Text.Json.JsonSerializerOptions{ WriteIndented = true}));
Console.WriteLine("LastDebugTrace:" + System.Text.Json.JsonSerializer.Serialize(connection.LastDebugTrace, new System.Text.Json.JsonSerializerOptions{ WriteIndented = true}));
```

### SQLite

Use `DbSqlLikeMem.Sqlite` for lightweight SQLite-oriented demos in the browser. The sample below uses version `3`.

```csharp
// @nuget: DbSqlLikeMem
// @nuget: DbSqlLikeMem.Sqlite

using System;
using System.Data;
using DbSqlLikeMem.Sqlite;

var db = new SqliteDbMock(version: 3);
var users = db.AddTable("users");
users.AddColumn("Id", DbType.Int32, false);
users.AddColumn("Name", DbType.String, false);
users.AddPrimaryKeyIndexes("id");

using var connection = new SqliteConnectionMock(db);
connection.Open();

using var command = connection.CreateCommand();
command.CommandText = "INSERT INTO users (Id, Name) VALUES (1, 'Alice')";
command.ExecuteNonQuery();

command.CommandText = "SELECT Name FROM users WHERE Id = 1";
Console.WriteLine(command.ExecuteScalar());

connection.DebugSql("SELECT Name FROM users WHERE Id = 1");
Console.WriteLine(connection.LastExecutionPlan);
Console.WriteLine("Metrics:" + System.Text.Json.JsonSerializer.Serialize(connection.Metrics, new System.Text.Json.JsonSerializerOptions{ WriteIndented = true}));
Console.WriteLine("LastDebugTrace:" + System.Text.Json.JsonSerializer.Serialize(connection.LastDebugTrace, new System.Text.Json.JsonSerializerOptions{ WriteIndented = true}));
```

### DB2

Use `DbSqlLikeMem.Db2` when you want IBM DB2-flavored testing without a DB2 server. The sample below uses version `11`.

```csharp
// @nuget: DbSqlLikeMem
// @nuget: DbSqlLikeMem.Db2

using System;
using System.Data;
using DbSqlLikeMem.Db2;

var db = new Db2DbMock(version: 11);
var users = db.AddTable("users");
users.AddColumn("Id", DbType.Int32, false);
users.AddColumn("Name", DbType.String, false);
users.AddPrimaryKeyIndexes("id");

using var connection = new Db2ConnectionMock(db);
connection.Open();

using var command = connection.CreateCommand();
command.CommandText = "INSERT INTO users (Id, Name) VALUES (1, 'Alice')";
command.ExecuteNonQuery();

command.CommandText = "SELECT Name FROM users WHERE Id = 1";
Console.WriteLine(command.ExecuteScalar());

connection.DebugSql("SELECT Name FROM users WHERE Id = 1");
Console.WriteLine(connection.LastExecutionPlan);
Console.WriteLine("Metrics:" + System.Text.Json.JsonSerializer.Serialize(connection.Metrics, new System.Text.Json.JsonSerializerOptions{ WriteIndented = true}));
Console.WriteLine("LastDebugTrace:" + System.Text.Json.JsonSerializer.Serialize(connection.LastDebugTrace, new System.Text.Json.JsonSerializerOptions{ WriteIndented = true}));
```

## Good practices

- Keep one fiddle per provider so the packages and namespaces stay obvious.
- Keep the first example small enough to read in under 30 seconds.
- Print output with `Console.WriteLine` before introducing assertions or abstractions.
- Avoid Dapper, EF Core, DI, or interception in the first fiddle unless the goal is specifically to demonstrate those integrations.

## Limitations and notes

- The package version you reference must already be published on NuGet for .NET Fiddle to restore it.
- The sample depends on compiler and package compatibility in the .NET Fiddle environment.
- The main goal is quick demonstration, onboarding, and technical validation in the browser.

## Next steps

- Start from [Getting Started](Getting-Started) for a fuller installation and usage path.
- Use the provider pages for deeper provider-specific guidance: [MySQL](Provider-MySQL), [SQL Server](Provider-SQL-Server), [SQL Azure](Provider-SQL-Azure), [PostgreSQL / Npgsql](Provider-PostgreSQL-Npgsql), [Oracle](Provider-Oracle), [SQLite](Provider-SQLite), and [DB2](Provider-DB2).
- Return to the [repository README](https://github.com/christianulson/DbSqlLikeMem/blob/main/README.md) for the main project overview.
