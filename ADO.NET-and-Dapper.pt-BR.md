Idioma: [English](ADO.NET-and-Dapper) | Português (Brasil)

# ADO.NET e Dapper

DbSqlLikeMem permanece na superfície padrão de `DbConnection`, então você pode testar código de acesso a dados com padrões familiares de ADO.NET e manter os fluxos com Dapper legíveis.

## Quando começar por esta página

Use esta página quando quiser:

- escrever testes de repositório sobre uma conexão mockada por provider,
- executar SQL por comandos, transações, readers ou Dapper,
- adicionar interceptação sem trocar a biblioteca consumidora,
- manter o setup de teste próximo da forma como o código de produção já fala com o banco.

## Fluxo básico com ADO.NET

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

Use ADO.NET puro quando o teste precisar de controle direto sobre comandos, transações, parâmetros, readers ou savepoints.

## Fluxo básico com Dapper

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

Use Dapper quando o código de produção já depende dele ou quando você quiser testes mais concisos para query e mapping.

## Setup compacto com factory

```csharp
var (db, connection) = DbMockConnectionFactory.CreateSqliteWithTables(
    d => d.AddTable("Users",
        [new Col("Id", DataTypeDef.Int32()), new Col("Name", DataTypeDef.String())],
        [new Dictionary<int, object?> { [0] = 1, [1] = "Ana" }]));

connection.Open();
```

Use a factory quando quiser um setup curto dentro do teste e não precisar de uma fixture maior.

## Adicione interceptação sem mudar o uso do Dapper

```csharp
using Dapper;

var recorder = new RecordingDbConnectionInterceptor();
using var connection = new SqliteConnectionMock(new SqliteDbMock())
    .WithInterceptors(recorder);

connection.Open();
var rows = connection.Query<int>("select 1").ToList();
```

Os wrappers de interceptação continuam em cima de `DbConnection`, então o Dapper segue funcionando sobre a conexão encapsulada.

Para um exemplo guiado desse fluxo, veja [Walkthrough de Dapper com Interceptação](Dapper-and-Interception-Walkthrough.pt-BR).

## Transações e estado volátil

Use a mesma conexão mockada para testes sensíveis a transação:

- `BeginTransaction()` para fluxos transacionais
- `CreateSavepoint(...)`, `RollbackToSavepoint(...)` e `ReleaseSavepoint(...)` para cenários com savepoint
- `db.ResetVolatileData()` quando quiser manter o schema, mas limpar linhas e resetar identity
- `connection.ResetAllVolatileData()` quando também precisar limpar estado temporário da conexão e invalidar savepoints

## Um default prático

Um bom default para times de aplicação é:

- usar conexões mockadas específicas por provider,
- manter os testes do dia a dia em ADO.NET ou Dapper,
- adicionar interceptação apenas em cenários que precisam de rastreabilidade ou simulação de resiliência,
- manter uma suíte menor com banco real para verificação final.

## Páginas relacionadas

- [Começando](Getting-Started.pt-BR)
- [Estratégia de Testes](Testing-Strategy.pt-BR)
- [Setup de DI e Interceptação](DI-and-Interception-Setup.pt-BR)
- [Interceptação de DbConnection](DbConnection-Interception.pt-BR)
- [Walkthrough de Dapper com Interceptação](Dapper-and-Interception-Walkthrough.pt-BR)
- [Transações e Dados Voláteis](Transactions-and-Volatile-Data.pt-BR)
- [Integrações com ORM e Testes](ORM-and-Test-Integrations.pt-BR)