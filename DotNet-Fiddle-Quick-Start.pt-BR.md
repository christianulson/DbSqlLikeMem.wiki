Idioma: [English](DotNet-Fiddle-Quick-Start) | Português (Brasil)

# Começando no .NET Fiddle

Esta página mostra como experimentar o DbSqlLikeMem no navegador com o .NET Fiddle para que clientes, testadores e equipes técnicas validem código orientado a SQL sem instalar um banco real.

Use esses fiddles para testes rápidos, validação local, onboarding e demonstrações. Eles não substituem bancos de produção nem a validação final contra o provider real.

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
Console.WriteLine(connection.Metrics);
Console.WriteLine(connection.LastDebugTrace);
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
Console.WriteLine(connection.Metrics);
Console.WriteLine(connection.LastDebugTrace);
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
Console.WriteLine(connection.Metrics);
Console.WriteLine(connection.LastDebugTrace);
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
Console.WriteLine(connection.Metrics);
Console.WriteLine(connection.LastDebugTrace);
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
Console.WriteLine(connection.Metrics);
Console.WriteLine(connection.LastDebugTrace);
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
Console.WriteLine(connection.Metrics);
Console.WriteLine(connection.LastDebugTrace);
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
Console.WriteLine(connection.Metrics);
Console.WriteLine(connection.LastDebugTrace);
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
Console.WriteLine(connection.Metrics);
Console.WriteLine(connection.LastDebugTrace);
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
