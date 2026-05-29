Idioma: [English](Home) | Português (Brasil)

# Wiki do DbSqlLikeMem

DbSqlLikeMem é um ecossistema de testes SQL em memória para times .NET que querem testes rápidos e determinísticos sem subir um banco real a cada execução.

Esta wiki foi organizada para desenvolvedores que precisam instalar a biblioteca, escolher o provider correto, escrever testes, entender o comportamento por dialeto e descobrir o ecossistema complementar ao pacote core.

## Último Comparativo

- [Página inicial dos resultados](BenchmarkResults/Home.pt-BR)
- [Comparativo contra Bancos](performance-matrix)
- [Comparativo Features Especificas do App](performance-matrix-app-specific)

## Jornada típica do cliente

1. Comece por [Começando](Getting-Started.pt-BR) para o primeiro teste orientado a SQL.
2. Vá para [Escolha do Provider](Provider-Selection.pt-BR) para definir o pacote de dialeto correto.
3. Use [ADO.NET e Dapper](ADO.NET-and-Dapper.pt-BR) ou [Setup de DI e Interceptação](DI-and-Interception-Setup.pt-BR) conforme a aplicação cria conexões.
4. Adicione [Observabilidade e Debugging](Observability-and-Debugging.pt-BR) quando um cenário precisar de mais visibilidade.
5. Use [Performance da Suíte de Testes](Performance-of-Test-Suites.pt-BR) e [Migração de Testes com Banco Real](Migration-from-Real-DB-Tests.pt-BR) quando a suíte começar a crescer.

## Escolha seu caminho

- Primeiro teste orientado a SQL: [Começando](Getting-Started.pt-BR)
- Testar o DbSqlLikeMem no navegador: [Começando no .NET Fiddle](DotNet-Fiddle-Quick-Start.pt-BR)
- Escolher o dialeto correto: [Escolha do Provider](Provider-Selection.pt-BR)
- Montar uma suíte sustentável: [Estratégia de Testes](Testing-Strategy.pt-BR)
- Configurar DI ou interceptação: [Setup de DI e Interceptação](DI-and-Interception-Setup.pt-BR)
- Debugar um cenário com falha: [Observabilidade e Debugging](Observability-and-Debugging.pt-BR)
- Comparar hotspots por provider: [Resumo da Matriz de Compatibilidade](Compatibility-Matrix-Summary.pt-BR)
- Otimizar uma suíte em crescimento: [Performance da Suíte de Testes](Performance-of-Test-Suites.pt-BR)

## Comece por aqui

- [Começando](Getting-Started.pt-BR)
- [Começando no .NET Fiddle](DotNet-Fiddle-Quick-Start.pt-BR)
- [Escolha do Provider](Provider-Selection.pt-BR)
- [Provedores e Compatibilidade](Providers-and-Compatibility.pt-BR)

## Fluxos centrais

- [ADO.NET e Dapper](ADO.NET-and-Dapper.pt-BR)
- [Interceptação de DbConnection](DbConnection-Interception.pt-BR)
- [Setup de DI e Interceptação](DI-and-Interception-Setup.pt-BR)
- [Estratégia de Testes](Testing-Strategy.pt-BR)
- [Diagnóstico e Planos de Execução](Diagnostics-and-Execution-Plans.pt-BR)
- [Limitações e Gaps Conhecidos](Limitations-and-Known-Gaps.pt-BR)

## Guias práticos

- [Receitas e Cenários Comuns](Recipes-and-Common-Scenarios.pt-BR)
- [Transações e Dados Voláteis](Transactions-and-Volatile-Data.pt-BR)
- [Snapshots de Schema e Replay](Schema-Snapshots-and-Replay.pt-BR)
- [FAQ e Troubleshooting](FAQ-and-Troubleshooting.pt-BR)

## Walkthroughs guiados

- [Walkthrough de Dapper com Interceptação](Dapper-and-Interception-Walkthrough.pt-BR)
- [Fixture com Snapshot em CI](Snapshot-Fixture-in-CI.pt-BR)
- [Troubleshooting por Provider](Troubleshooting-by-Provider.pt-BR)

## Guias avançados

- [Observabilidade e Debugging](Observability-and-Debugging.pt-BR)
- [Receitas Específicas por Provider](Provider-Specific-Recipes.pt-BR)
- [Exemplos por Arquitetura](Examples-by-Architecture.pt-BR)
- [Migração de Testes com Banco Real](Migration-from-Real-DB-Tests.pt-BR)
- [Performance da Suíte de Testes](Performance-of-Test-Suites.pt-BR)
- [Resumo da Matriz de Compatibilidade](Compatibility-Matrix-Summary.pt-BR)
- [Glossário](Glossary.pt-BR)

## Atalhos rápidos de avaliação

- Smoke test no navegador: [Começando no .NET Fiddle](DotNet-Fiddle-Quick-Start.pt-BR)
- Testes de repositório ou serviço: [ADO.NET e Dapper](ADO.NET-and-Dapper.pt-BR)
- Comparação de SQL sensível a provider: [Resumo da Matriz de Compatibilidade](Compatibility-Matrix-Summary.pt-BR)
- Dapper com diagnósticos: [Walkthrough de Dapper com Interceptação](Dapper-and-Interception-Walkthrough.pt-BR)
- Reuso de fixture em CI: [Fixture com Snapshot em CI](Snapshot-Fixture-in-CI.pt-BR)
- Limites finais e risco: [Limitações e Gaps Conhecidos](Limitations-and-Known-Gaps.pt-BR)

## Ecossistema

- [Extensões e Ecossistema](Extensions-and-Ecosystem.pt-BR)
- [Integrações com ORM e Testes](ORM-and-Test-Integrations.pt-BR)
- [Integração com MiniProfiler](MiniProfiler-Integration.pt-BR)
- [Extensão do Visual Studio](Visual-Studio-Extension.pt-BR)
- [Extensão do VS Code](VS-Code-Extension.pt-BR)

## Providers

- [MySQL](Provider-MySQL.pt-BR)
- [MariaDB](Provider-MariaDB.pt-BR)
- [Firebird](Provider-Firebird.pt-BR)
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
