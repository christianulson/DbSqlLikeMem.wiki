Language: English | [Português (Brasil)](Home.pt-BR)

# DbSqlLikeMem Wiki

DbSqlLikeMem is an in-memory SQL testing ecosystem for .NET teams that want fast, deterministic tests without spinning up a real database for every run.

This wiki is organized for developers who need to install the library, choose the right provider, write tests, understand dialect behavior, and discover the broader ecosystem around the core package.

## Start here

- [Getting Started](Getting-Started)
- [Provider Selection](Provider-Selection)
- [Providers and Compatibility](Providers-and-Compatibility)

## Core workflows

- [ADO.NET and Dapper](ADO.NET-and-Dapper)
- [DbConnection Interception](DbConnection-Interception)
- [Diagnostics and Execution Plans](Diagnostics-and-Execution-Plans)
- [Limitations and Known Gaps](Limitations-and-Known-Gaps)

## Practical guides

- [Recipes and Common Scenarios](Recipes-and-Common-Scenarios)
- [Transactions and Volatile Data](Transactions-and-Volatile-Data)
- [Schema Snapshots and Replay](Schema-Snapshots-and-Replay)
- [FAQ and Troubleshooting](FAQ-and-Troubleshooting)

## Ecosystem

- [Extensions and Ecosystem](Extensions-and-Ecosystem)
- [ORM and Test Integrations](ORM-and-Test-Integrations)
- [MiniProfiler Integration](MiniProfiler-Integration)
- [Visual Studio Extension](Visual-Studio-Extension)
- [VS Code Extension](VS-Code-Extension)

## Providers

- [MySQL](Provider-MySQL)
- [SQL Server](Provider-SQL-Server)
- [SQL Azure](Provider-SQL-Azure)
- [PostgreSQL / Npgsql](Provider-PostgreSQL-Npgsql)
- [Oracle](Provider-Oracle)
- [SQLite](Provider-SQLite)
- [DB2](Provider-DB2)

## When to use DbSqlLikeMem

- You want repeatable repository or service tests with SQL behavior.
- You need provider-specific ADO.NET mocks and dialect-aware parsing.
- You want Dapper-friendly test flows with deterministic setup and teardown.
- You need a fast feedback loop before real-database integration tests.

## When not to use it alone

- You need exact production query-plan behavior or performance benchmarks.
- You are validating database engine internals, server configuration, or vendor tooling.
- Your release gate requires full end-to-end verification against the real provider.

## Repository links

- [Main README](https://github.com/christianulson/DbSqlLikeMem/blob/main/README.md)
- [Repository docs index](https://github.com/christianulson/DbSqlLikeMem/blob/main/docs/README.md)
- [Feature backlog](https://github.com/christianulson/DbSqlLikeMem/blob/main/docs/features-backlog/index.md)
- [Maintainer resources](Maintainer-Resources)