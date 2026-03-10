Language: English | [Português (Brasil)](Provider-Selection.pt-BR)

# Provider Selection

## Choose the package by dialect

| Provider | Package | Best fit |
| --- | --- | --- |
| MySQL | `DbSqlLikeMem.MySql` | MySQL-focused repositories, services, and Dapper tests |
| SQL Server | `DbSqlLikeMem.SqlServer` | T-SQL-oriented applications and SQL Server-specific test flows |
| SQL Azure | `DbSqlLikeMem.SqlAzure` | Azure SQL compatibility-level validation |
| PostgreSQL | `DbSqlLikeMem.Npgsql` | PostgreSQL applications using Npgsql |
| Oracle | `DbSqlLikeMem.Oracle` | Oracle-style SQL, sequence usage, and dialect-sensitive tests |
| SQLite | `DbSqlLikeMem.Sqlite` | Lightweight local test suites and SQLite-flavored behavior |
| DB2 | `DbSqlLikeMem.Db2` | DB2-oriented repositories and provider-specific SQL behavior |

## Selection checklist

- Match the provider package to the SQL dialect you ship against.
- Check the simulated-version range before relying on version-sensitive syntax.
- Prefer one provider package per test project or test suite when possible.
- Use [Providers and Compatibility](Providers-and-Compatibility) before documenting support assumptions in your own codebase.

## Good next pages

- Use [Compatibility Matrix Summary](Compatibility-Matrix-Summary) for a quick hotspot comparison.
- Use [Provider-Specific Recipes](Provider-Specific-Recipes) when the team needs example-driven dialect guidance.
- Use [Troubleshooting by Provider](Troubleshooting-by-Provider) when a SQL shape works in one provider but fails in another.

## Related pages

- [Getting Started](Getting-Started)
- [Providers and Compatibility](Providers-and-Compatibility)
- [Compatibility Matrix Summary](Compatibility-Matrix-Summary)
- [Troubleshooting by Provider](Troubleshooting-by-Provider)
- [MySQL](Provider-MySQL)
- [SQL Server](Provider-SQL-Server)
- [SQL Azure](Provider-SQL-Azure)
- [PostgreSQL / Npgsql](Provider-PostgreSQL-Npgsql)
- [Oracle](Provider-Oracle)
- [SQLite](Provider-SQLite)
- [DB2](Provider-DB2)