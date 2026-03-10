Idioma: [English](ADO.NET-and-Dapper) | Português (Brasil)

# ADO.NET e Dapper

DbSqlLikeMem permanece na superfície padrão de `DbConnection`, então você pode escrever testes com padrões familiares de ADO.NET e manter os fluxos com Dapper legíveis.

## Padrão comum de uso

```csharp
using DbSqlLikeMem.Sqlite;
using Dapper;

var db = new SqliteDbMock();
using var connection = new SqliteConnectionMock(db);
connection.Open();

var rows = connection.Query("select 1 as Id").ToList();
```

## O que já está coberto

- Mocks de conexão, comando, reader e transação por provider
- Definição fluente de schema e seed de dados
- Execução de queries pela API padrão de ADO.NET
- Uso amigável com Dapper sobre a mesma superfície mockada
- Setup determinístico para testes de repositório e serviço

## Fluxo recomendado

- Defina as tabelas ou o schema que o cenário precisa.
- Abra a conexão mock como faria com o provider real.
- Execute SQL com ADO.NET puro ou Dapper.
- Adicione [Interceptação de DbConnection](DbConnection-Interception.pt-BR) quando precisar de tracing, logging, simulação de resiliência ou diagnósticos ao redor do ciclo de vida da conexão.

## Páginas relacionadas

- [Começando](Getting-Started.pt-BR)
- [Interceptação de DbConnection](DbConnection-Interception.pt-BR)
- [Diagnóstico e Planos de Execução](Diagnostics-and-Execution-Plans.pt-BR)
- [Integrações com ORM e Testes](ORM-and-Test-Integrations.pt-BR)