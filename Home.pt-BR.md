Idioma: [English](Home) | Português (Brasil)

# Wiki do DbSqlLikeMem

DbSqlLikeMem é um ecossistema de testes SQL em memória para times .NET que querem testes rápidos e determinísticos sem subir um banco real a cada execução.

Esta wiki foi organizada para desenvolvedores que precisam instalar a biblioteca, escolher o provider correto, escrever testes, entender o comportamento por dialeto e descobrir o ecossistema complementar ao pacote core.

## Comece por aqui

- [Começando](Getting-Started.pt-BR)
- [Escolha do Provider](Provider-Selection.pt-BR)
- [Provedores e Compatibilidade](Providers-and-Compatibility.pt-BR)

## Fluxos centrais

- [ADO.NET e Dapper](ADO.NET-and-Dapper.pt-BR)
- [Interceptação de DbConnection](DbConnection-Interception.pt-BR)
- [Diagnóstico e Planos de Execução](Diagnostics-and-Execution-Plans.pt-BR)
- [Limitações e Gaps Conhecidos](Limitations-and-Known-Gaps.pt-BR)

## Guias práticos

- [Receitas e Cenários Comuns](Recipes-and-Common-Scenarios.pt-BR)
- [Transações e Dados Voláteis](Transactions-and-Volatile-Data.pt-BR)
- [Snapshots de Schema e Replay](Schema-Snapshots-and-Replay.pt-BR)
- [FAQ e Troubleshooting](FAQ-and-Troubleshooting.pt-BR)

## Ecossistema

- [Extensões e Ecossistema](Extensions-and-Ecosystem.pt-BR)
- [Integrações com ORM e Testes](ORM-and-Test-Integrations.pt-BR)
- [Integração com MiniProfiler](MiniProfiler-Integration.pt-BR)
- [Extensão do Visual Studio](Visual-Studio-Extension.pt-BR)
- [Extensão do VS Code](VS-Code-Extension.pt-BR)

## Providers

- [MySQL](Provider-MySQL.pt-BR)
- [SQL Server](Provider-SQL-Server.pt-BR)
- [SQL Azure](Provider-SQL-Azure.pt-BR)
- [PostgreSQL / Npgsql](Provider-PostgreSQL-Npgsql.pt-BR)
- [Oracle](Provider-Oracle.pt-BR)
- [SQLite](Provider-SQLite.pt-BR)
- [DB2](Provider-DB2.pt-BR)

## Quando usar o DbSqlLikeMem

- Quando você quer testes repetíveis de repositórios ou serviços com comportamento SQL.
- Quando precisa de mocks ADO.NET por provider e parsing sensível ao dialeto.
- Quando quer fluxos compatíveis com Dapper e setup/teardown determinísticos.
- Quando precisa de feedback rápido antes dos testes de integração com banco real.

## Quando ele não deve andar sozinho

- Quando você precisa do plano de execução real de produção ou de benchmark de performance.
- Quando está validando internals do engine, configuração de servidor ou tooling do fornecedor.
- Quando o gate final da release exige validação end-to-end no provider real.

## Links do repositório

- [README principal](https://github.com/christianulson/DbSqlLikeMem/blob/main/README.md)
- [Índice da documentação](https://github.com/christianulson/DbSqlLikeMem/blob/main/docs/README.md)
- [Backlog funcional](https://github.com/christianulson/DbSqlLikeMem/blob/main/docs/features-backlog/index.md)
- [Recursos para mantenedores](Maintainer-Resources.pt-BR)