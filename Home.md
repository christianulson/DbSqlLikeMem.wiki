Language: English | [Português (Brasil)](Home.pt-BR)

# DbSqlLikeMem Wiki

DbSqlLikeMem is an in-memory SQL testing ecosystem for .NET teams that want fast, deterministic tests without spinning up a real database for every run.

This wiki is organized for developers who need to install the library, choose the right provider, write tests, understand dialect behavior, and discover the broader ecosystem around the core package.

## Last Bechmarch

- [Benchmark results landing page](BenchmarkResults/Home)
- [Bechmarch cross DB](performance-matrix)
- [Bechmarch App Specific Features](performance-matrix-app-specific)

## Typical customer journey

1. Start with [Getting Started](Getting-Started) for the first SQL-facing test.
2. Move to [Provider Selection](Provider-Selection) to choose the right dialect package.
3. Use [ADO.NET and Dapper](ADO.NET-and-Dapper) or [DI and Interception Setup](DI-and-Interception-Setup) based on how the application creates connections.
4. Add [Observability and Debugging](Observability-and-Debugging) when a scenario needs more insight.
5. Use [Performance of Test Suites](Performance-of-Test-Suites) and [Migration from Real DB Tests](Migration-from-Real-DB-Tests) when the suite starts to scale.

## Choose your path

- First SQL-facing test: [Getting Started](Getting-Started)
- Try DbSqlLikeMem in the browser: [DotNet Fiddle Quick Start](DotNet-Fiddle-Quick-Start)
- Pick the right dialect: [Provider Selection](Provider-Selection)
- Design a sustainable suite: [Testing Strategy](Testing-Strategy)
- Wire DI or interception: [DI and Interception Setup](DI-and-Interception-Setup)
- Debug a failing scenario: [Observability and Debugging](Observability-and-Debugging)
- Compare provider hotspots: [Compatibility Matrix Summary](Compatibility-Matrix-Summary)
- Optimize a growing suite: [Performance of Test Suites](Performance-of-Test-Suites)

## Start here

- [Getting Started](Getting-Started)
- [DotNet Fiddle Quick Start](DotNet-Fiddle-Quick-Start)
- [Provider Selection](Provider-Selection)
- [Providers and Compatibility](Providers-and-Compatibility)

## Core workflows

- [ADO.NET and Dapper](ADO.NET-and-Dapper)
- [DbConnection Interception](DbConnection-Interception)
- [DI and Interception Setup](DI-and-Interception-Setup)
- [Testing Strategy](Testing-Strategy)
- [Diagnostics and Execution Plans](Diagnostics-and-Execution-Plans)
- [Limitations and Known Gaps](Limitations-and-Known-Gaps)

## Practical guides

- [Recipes and Common Scenarios](Recipes-and-Common-Scenarios)
- [Transactions and Volatile Data](Transactions-and-Volatile-Data)
- [Schema Snapshots and Replay](Schema-Snapshots-and-Replay)
- [FAQ and Troubleshooting](FAQ-and-Troubleshooting)

## Guided walkthroughs

- [Dapper and Interception Walkthrough](Dapper-and-Interception-Walkthrough)
- [Snapshot Fixture in CI](Snapshot-Fixture-in-CI)
- [Troubleshooting by Provider](Troubleshooting-by-Provider)

## Advanced guides

- [Observability and Debugging](Observability-and-Debugging)
- [Provider-Specific Recipes](Provider-Specific-Recipes)
- [Examples by Architecture](Examples-by-Architecture)
- [Migration from Real DB Tests](Migration-from-Real-DB-Tests)
- [Performance of Test Suites](Performance-of-Test-Suites)
- [Compatibility Matrix Summary](Compatibility-Matrix-Summary)
- [Glossary](Glossary)

## Fast evaluation shortcuts

- Browser-based smoke test: [DotNet Fiddle Quick Start](DotNet-Fiddle-Quick-Start)
- Repository or service tests: [ADO.NET and Dapper](ADO.NET-and-Dapper)
- Provider-sensitive SQL comparison: [Compatibility Matrix Summary](Compatibility-Matrix-Summary)
- Dapper plus diagnostics: [Dapper and Interception Walkthrough](Dapper-and-Interception-Walkthrough)
- CI fixture reuse: [Snapshot Fixture in CI](Snapshot-Fixture-in-CI)
- Final risk boundaries: [Limitations and Known Gaps](Limitations-and-Known-Gaps)

## Ecosystem

- [Extensions and Ecosystem](Extensions-and-Ecosystem)
- [ORM and Test Integrations](ORM-and-Test-Integrations)
- [MiniProfiler Integration](MiniProfiler-Integration)
- [Visual Studio Extension](Visual-Studio-Extension)
- [VS Code Extension](VS-Code-Extension)

## Providers

- [MySQL](Provider-MySQL)
- [MariaDB](Provider-MariaDB)
- [Firebird](Provider-Firebird)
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
- [Getting started guide](https://github.com/christianulson/DbSqlLikeMem/blob/main/docs/getting-started.md)
- [Providers and features archive](https://github.com/christianulson/DbSqlLikeMem/blob/main/docs/old/providers-and-features.md)
- [Publishing guide](https://github.com/christianulson/DbSqlLikeMem/blob/main/docs/publishing.md)
- [Feature backlog](https://github.com/christianulson/DbSqlLikeMem/blob/main/docs/features-backlog/index.md)
- [Maintainer resources](Maintainer-Resources)
