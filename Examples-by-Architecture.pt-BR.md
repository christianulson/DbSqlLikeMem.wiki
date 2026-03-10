Idioma: [English](Examples-by-Architecture) | Português (Brasil)

# Exemplos por Arquitetura

Esta página agrupa padrões comuns de uso do DbSqlLikeMem por arquitetura de aplicação, para que o time encontre um ponto de partida mais próximo da forma como o código está organizado.

## Repositório com Dapper

Use isso quando os repositórios executam SQL direto com Dapper e você quer testes concisos.

```csharp
using Dapper;

var (db, connection) = DbMockConnectionFactory.CreateSqliteWithTables(
    d => d.AddTable("Users",
        [new Col("Id", DataTypeDef.Int32()), new Col("Name", DataTypeDef.String())],
        [new Dictionary<int, object?> { [0] = 1, [1] = "Ana" }]));

connection.Open();
var user = connection.QuerySingle<(int Id, string Name)>("select Id, Name from Users where Id = @id", new { id = 1 });
```

## Serviço com transação explícita

Use isso quando o serviço da aplicação coordena múltiplos comandos e limites transacionais.

```csharp
using var connection = new SqliteConnectionMock(new SqliteDbMock());
connection.Open();

using var tx = connection.BeginTransaction();
connection.CreateSavepoint("before_update");

// execute aqui a lógica do serviço

connection.RollbackToSavepoint("before_update");
```

## Query handler em CQRS

Use isso quando um query handler precisa apenas de um read model pequeno e de linhas seed determinísticas.

- Faça seed apenas das tabelas necessárias para o handler.
- Mantenha a projeção SQL perto do teste.
- Valide mapping e ordenação no mesmo cenário.

## Background job ou pipeline de importação

Use isso quando um fluxo em lote depende de uma estrutura maior e cara de reconstruir em todo teste.

- Exporte um schema snapshot reutilizável.
- Importe o snapshot na fixture do job.
- Resete os dados voláteis entre os casos de teste.

## Host com DI ou teste estilo integração

Use isso quando a aplicação resolve conexões via DI ou factory.

- Registre interceptors nativos com os helpers `AddDbInterception*`.
- Registre uma factory com interceptação por `AddDbInterceptionConnectionFactory(...)`.
- Mantenha recording ou logging ativos apenas nas fixtures que realmente precisarem desses sinais extras.

## Bons defaults arquiteturais

- Mantenha setup pequeno e local para testes no nível de repositório.
- Leve estruturas repetidas para fixtures ou snapshots em testes de workflow e batch.
- Reserve cobertura com provider real para caminhos de infraestrutura críticos em produção.

## Páginas relacionadas

- [ADO.NET e Dapper](ADO.NET-and-Dapper.pt-BR)
- [Estratégia de Testes](Testing-Strategy.pt-BR)
- [Setup de DI e Interceptação](DI-and-Interception-Setup.pt-BR)
- [Snapshots de Schema e Replay](Schema-Snapshots-and-Replay.pt-BR)
- [Migração de Testes com Banco Real](Migration-from-Real-DB-Tests.pt-BR)