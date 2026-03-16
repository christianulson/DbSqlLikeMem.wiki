Idioma: [English](DotNet-Fiddle-Quick-Start) | Português (Brasil)

# Começando no .NET Fiddle

Esta página mostra como experimentar o DbSqlLikeMem no navegador com o .NET Fiddle para que clientes, testadores e equipes técnicas validem código orientado a SQL sem instalar um banco real.

Use esses fiddles para testes rápidos, validação local, onboarding e demonstrações. Eles não substituem bancos de produção nem a validação final contra o provider real.
link: [.NET Fiddle](https://dotnetfiddle.net/)

## Pré-requisitos

Antes de colar um exemplo no .NET Fiddle:

1. Selecione o template `Console`.
2. Prefira o compilador `.NET 8` quando ele estiver disponível.
3. Adicione via NuGet o pacote core e um pacote de provider, ou mantenha as diretivas `@nuget` mostradas abaixo.

Cada exemplo desta página usa:

- `DbSqlLikeMem`
- Um pacote de provider, como `DbSqlLikeMem.SqlServer`

## Exemplo base comum

O padrão é o mesmo para todos os providers:

1. Adicionar o pacote core.
2. Adicionar o pacote do provider.
3. Criar o `DbMock` do provider.
4. Criar uma tabela.
5. Inserir dados.
6. Consultar dados.
7. Imprimir o resultado com `Console.WriteLine`.

Este exemplo compacto usa SQLite por ser a configuração mais curta:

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

A chamada extra para `DebugSql(...)` captura um trace de runtime retido para a mesma consulta, permitindo imprimir `LastDebugTrace` junto com o resultado.

## Exemplos por provider

### MySQL

Use `DbSqlLikeMem.MySql` quando quiser comportamento SQL com semântica de MySQL no navegador. A documentação normalmente fala em MySQL `8.0` e `8.4`, enquanto a API do provider usa `80` e `84`.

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

Use `DbSqlLikeMem.SqlServer` para testes rápidos orientados a T-SQL e validação de repositórios.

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

Use `DbSqlLikeMem.SqlAzure` quando quiser níveis de compatibilidade do SQL Azure sem infraestrutura externa. O exemplo abaixo usa o nível `160`, que no mock atual corresponde à família do SQL Server 2022.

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

Use `DbSqlLikeMem.Oracle` para fluxos rápidos de validação com semântica inspirada em Oracle. O exemplo abaixo usa a versão `23`.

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

Use `DbSqlLikeMem.Npgsql` para testes com semântica PostgreSQL e superfície do provider Npgsql. O exemplo abaixo usa a versão `17`.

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

Use `DbSqlLikeMem.Sqlite` para demonstrações leves com semântica inspirada em SQLite no navegador. O exemplo abaixo usa a versão `3`.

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

Use `DbSqlLikeMem.Db2` quando quiser testes com semântica IBM DB2 sem subir um servidor DB2. O exemplo abaixo usa a versão `11`.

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

## Boas práticas

- Mantenha um fiddle por provider para deixar pacotes e namespaces explícitos.
- Deixe o primeiro exemplo pequeno o bastante para ser lido em menos de 30 segundos.
- Mostre a saída com `Console.WriteLine` antes de introduzir asserções ou abstrações.
- Evite Dapper, EF Core, DI ou interceptação no primeiro fiddle, a menos que esse seja exatamente o objetivo da demonstração.

## Limitações e observações

- A versão do pacote precisa já estar publicada no NuGet para o .NET Fiddle conseguir restaurá-la.
- O exemplo depende da compatibilidade entre compilador e pacotes no ambiente do .NET Fiddle.
- O objetivo principal é demonstração rápida, onboarding e validação técnica no navegador.

## Próximos passos

- Comece por [Começando](Getting-Started.pt-BR) para um fluxo mais completo de instalação e uso.
- Use as páginas de provider para orientação específica: [MySQL](Provider-MySQL.pt-BR), [SQL Server](Provider-SQL-Server.pt-BR), [SQL Azure](Provider-SQL-Azure.pt-BR), [PostgreSQL / Npgsql](Provider-PostgreSQL-Npgsql.pt-BR), [Oracle](Provider-Oracle.pt-BR), [SQLite](Provider-SQLite.pt-BR) e [DB2](Provider-DB2.pt-BR).
- Volte ao [README principal do repositório](https://github.com/christianulson/DbSqlLikeMem/blob/main/README.md) para a visão geral do projeto.
