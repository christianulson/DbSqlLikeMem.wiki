Idioma: [English](Dapper-and-Interception-Walkthrough) | Português (Brasil)

# Walkthrough de Dapper com Interceptação

Este walkthrough é para times que já usam Dapper e querem diagnósticos melhores, recording de eventos ou simulação de resiliência sem mudar o formato do código de repositório.

## O que este walkthrough resolve

- Mantém o uso do Dapper inalterado.
- Adiciona recording, logging ou fault injection ao redor da mesma `DbConnection`.
- Permite inspecionar o que aconteceu depois de uma falha em SQL.

## Passo 1: crie a conexão mockada específica do provider

```csharp
using DbSqlLikeMem.Sqlite;
using Dapper;

var db = new SqliteDbMock();
var users = db.AddTable("Users");
users.AddColumn("Id", DbType.Int32, false, identity: true);
users.AddColumn("Name", DbType.String, false);

using var connection = new SqliteConnectionMock(db);
connection.Open();
```

## Passo 2: encapsule a mesma conexão com interceptação

```csharp
var recorder = new RecordingDbConnectionInterceptor();

using var intercepted = connection.WithInterception(options =>
{
    options.RecordingInterceptor = recorder;
    options.LogAction = Console.WriteLine;
});
```

A conexão encapsulada continua se comportando como uma `DbConnection` normal, então o Dapper segue funcionando sobre ela.

## Passo 3: execute as chamadas Dapper normalmente

```csharp
intercepted.Execute("insert into Users (Name) values (@name)", new { name = "Ana" });

var user = intercepted.QuerySingle<(int Id, string Name)>(
    "select Id, Name from Users where Name = @name",
    new { name = "Ana" });
```

## Passo 4: inspecione o que aconteceu

```csharp
var formattedEvents = recorder.GetFormattedEvents();
var lastTrace = intercepted.GetLastDebugTraceSnapshotText();
```

Use o recording interceptor para asserções sobre o fluxo de eventos e as APIs de debug trace para artefatos compactos já retidos.

## Quando adicionar fault injection

Adicione `FaultInjectionDbConnectionInterceptor` quando o teste tratar de retry, timeout, latência ou lógica de tratamento de falha.

```csharp
using var intercepted = connection.WithInterception(options =>
{
    options.UseRecording();
    options.UseFaultInjection(new FaultInjectionDbConnectionInterceptor
    {
        Latency = TimeSpan.FromMilliseconds(50)
    });
});
```

## Bom default para testes de repositório

- Mantenha o código Dapper inalterado.
- Comece apenas com recording.
- Adicione logging só quando o cenário for difícil de entender apenas com os traces retidos.
- Deixe simulação de resiliência em testes dedicados, em vez de todo teste.

## Páginas relacionadas

- [ADO.NET e Dapper](ADO.NET-and-Dapper.pt-BR)
- [Interceptação de DbConnection](DbConnection-Interception.pt-BR)
- [Setup de DI e Interceptação](DI-and-Interception-Setup.pt-BR)
- [Observabilidade e Debugging](Observability-and-Debugging.pt-BR)
- [Exemplos por Arquitetura](Examples-by-Architecture.pt-BR)