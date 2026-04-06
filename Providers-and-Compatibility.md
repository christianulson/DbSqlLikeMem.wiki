Language: English | [Português (Brasil)](Providers-and-Compatibility.pt-BR)

# Providers and Compatibility

## Supported providers

- MySQL
- MariaDB
- Firebird
- SQL Server
- SQL Azure
- Oracle
- PostgreSQL / Npgsql
- SQLite
- DB2

## What the compatibility story covers

- Dialect-aware parsing and execution for common DDL and DML flows
- Provider-specific syntax such as `ON DUPLICATE`, `ON CONFLICT`, pagination variants, and sequence syntax
- ADO.NET-friendly mocks for commands, readers, transactions, and connection lifecycle
- Dapper-friendly usage on top of the standard `DbConnection` surface
- Diagnostic execution plans and related runtime metrics for test feedback

## Best pages to check first

- [Compatibility Matrix Summary](Compatibility-Matrix-Summary) for a quick hotspot map
- [Provider-Specific Recipes](Provider-Specific-Recipes) for example-driven guidance
- [Provider Selection](Provider-Selection) when choosing the right package for a new test suite

## Compatibility hotspots to check early

- Version-sensitive SQL behavior by provider
- UPSERT shape by dialect
- Pagination syntax by database family
- Sequence syntax and schema qualification
- Temporary-table behavior and transaction expectations
- ORM- or tooling-specific adoption paths in the broader ecosystem

## Reference pages

- [MySQL](Provider-MySQL)
- [MariaDB](Provider-MariaDB)
- [Firebird](Provider-Firebird)
- [SQL Server](Provider-SQL-Server)
- [SQL Azure](Provider-SQL-Azure)
- [PostgreSQL / Npgsql](Provider-PostgreSQL-Npgsql)
- [Oracle](Provider-Oracle)
- [SQLite](Provider-SQLite)
- [DB2](Provider-DB2)

## Important expectations

- Compatibility is intentionally practical and test-oriented, not a promise to mirror every production-engine detail.
- Unsupported constructs should fail clearly so tests can surface gaps early.
- Execution-plan metrics are relative diagnostics in mock mode and should not be used as production benchmarks.

## Deeper repository references

- [SQL compatibility matrix](https://github.com/christianulson/DbSqlLikeMem/blob/main/docs/sql-compatibility-matrix.md)
- [Feature backlog](https://github.com/christianulson/DbSqlLikeMem/blob/main/docs/features-backlog/index.md)
- [Repository compatibility notes](https://github.com/christianulson/DbSqlLikeMem/blob/main/docs/old/providers-and-features.md)
